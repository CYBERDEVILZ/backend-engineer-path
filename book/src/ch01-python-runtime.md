# Chapter 1 — The Python Runtime, Honestly

Most Python developers operate on folklore. They know "the GIL is bad," "async is fast," "use multiprocessing for performance." The folklore is mostly wrong, or at least mostly incomplete, and it leads to backends that scale terribly for reasons their authors can't explain.

This chapter fixes that. By the end of it you should be able to look at any backend workload — a web request, a batch job, a websocket fan-out, a cron task — and answer two questions in under a minute: *should this be sync, threaded, async, or multiprocess?* and *what exactly will be the bottleneck?*

---

## 1.1 The GIL, in one paragraph that's actually correct

CPython has a Global Interpreter Lock. The GIL is a mutex that ensures only one thread executes Python bytecode at a time inside a single process. It exists because CPython's memory management (reference counting) is not thread-safe, and making it thread-safe would slow down single-threaded code by a meaningful amount. The GIL is released around blocking I/O calls (network, disk) and around C extensions that explicitly release it (NumPy, lxml, most database drivers). It is *not* released during pure-Python computation.

The implications:

- **CPU-bound pure-Python code does not benefit from threads.** Two threads doing math will run no faster than one thread doing math.
- **I/O-bound code benefits from threads.** While thread A is waiting for a network socket, the GIL is released and thread B can run.
- **`asyncio` solves the same problem as threads for I/O-bound work**, but more efficiently (no OS-level context switches, no thread stacks).
- **For CPU-bound work, you must escape the process** — multiprocessing, a C extension that releases the GIL, or a separate service.

(Python 3.13 ships an experimental "free-threaded" build with no GIL. It's real. It's not yet the default, and most C extensions haven't been audited for it. By the time you're reading this it may be more relevant; today, write code as if the GIL exists.)

---

## 1.2 The decision: sync, threaded, async, multiprocess

This is the table you should internalize. When someone asks "should this be async?" — this is the answer.

| Workload                                   | Right tool                          | Why |
|--------------------------------------------|-------------------------------------|-----|
| Web API mostly waiting on DB / HTTP / Redis | **async** (FastAPI + async drivers) | Tens of thousands of concurrent connections per process |
| Web API where one request does heavy CPU work | **sync** (gunicorn workers) + offload CPU to a queue | Async will starve the event loop |
| Web API calling a sync-only library you can't replace | **`asyncio.to_thread()`** for that one call | Don't poison the entire app's async story |
| Batch script crunching numbers              | **multiprocessing** or a C library  | GIL blocks parallel Python execution |
| Background workers (Celery, ARQ)            | **async** if I/O-bound, **prefork** if CPU-bound | Same logic, different process |
| WebSocket server with 100k connections      | **async**                            | Threads don't scale to 100k stacks |
| Fan-out to many APIs concurrently           | **async** with `asyncio.gather`      | The cleanest model for "do N things at once" |

A useful mental rule: **if the bottleneck is waiting on something else, async wins. If the bottleneck is your CPU, multiprocessing or a C extension wins. Threads are the awkward middle that's almost never the right answer in Python in 2026, except for one-off "I need to call this sync function from async code" situations.**

---

## 1.3 The event loop, just enough to debug it

`asyncio` is a single-threaded scheduler. There is one event loop per thread (effectively per process for most apps). The loop maintains a queue of *tasks* that are ready to run. When a task hits an `await` on something that isn't ready (e.g., a network read with no bytes available), the task suspends and the loop runs the next ready task.

This model has one fatal failure mode: **if any task does CPU work without `await`, the entire loop is blocked.** Every other request, every websocket, every background task — all frozen until the offending coroutine returns control.

```python
# Catastrophic. Every other request waits 2 seconds.
@app.get("/hash")
async def hash_endpoint(text: str):
    return {"hash": expensive_pure_python_hash(text)}  # blocks the loop

# Correct.
@app.get("/hash")
async def hash_endpoint(text: str):
    result = await asyncio.to_thread(expensive_pure_python_hash, text)
    return {"hash": result}
```

`asyncio.to_thread` runs the function in the default executor (a `ThreadPoolExecutor`). Because hashing is pure-Python CPU work, the thread will hold the GIL — but the *event loop thread* is free to keep serving requests. This is the right pattern for single-call escapes.

For systematic CPU work, send it to a worker process via a queue. We'll cover this in Chapter 9.

### The "why" of `await`

`await` is not magic. It's a yield point — it says "I am about to suspend; the loop may run other things; come back when this is done." A function with no `await`s in it that's marked `async def` is a lie: it runs to completion and blocks the loop just like a sync function. This is the most common bug in async codebases written by people coming from sync backgrounds. If your async function never `await`s, it shouldn't be async.

---

## 1.4 The cost of a coroutine vs the cost of a thread

Concrete numbers, because folklore needs to be replaced with facts:

- A native OS thread on Linux has an 8 MB stack by default. 10,000 threads = 80 GB of address space. (You won't actually allocate 80 GB of RAM because pages are demand-loaded, but you'll exhaust file descriptors and scheduler capacity well before that.)
- A coroutine in Python is a few hundred bytes plus its frame. 100,000 coroutines comfortably fit in a few hundred MB.
- Context switching between threads goes through the kernel. Switching between coroutines is a function call.

**Practical implication:** any time the workload is "many concurrent connections, each mostly waiting" — chat servers, real-time feeds, websocket fan-out, long-polling — async is not just preferable, it's the only thing that works.

---

## 1.5 Project layout that scales past 50k lines

The default `flask new` / "put everything in `main.py`" structure dies around 5,000 lines. The structure below has survived in codebases I've worked in past 100k. It uses the modern **`src/` layout**, which most Python tooling has standardized on.

```
my_service/
├── pyproject.toml
├── README.md
├── .env.example
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── alembic/
│   ├── env.py
│   └── versions/
├── tests/
│   ├── conftest.py
│   ├── unit/
│   ├── integration/
│   └── e2e/
└── src/
    └── my_service/
        ├── __init__.py
        ├── main.py              # FastAPI app construction
        ├── config.py            # pydantic-settings, single source of truth
        ├── logging.py           # structlog setup
        ├── api/
        │   ├── __init__.py
        │   ├── deps.py          # shared FastAPI dependencies
        │   ├── errors.py        # exception handlers
        │   └── v1/
        │       ├── __init__.py
        │       ├── orders.py
        │       └── users.py
        ├── domain/              # pure business logic, no framework imports
        │   ├── orders/
        │   │   ├── models.py    # domain entities (dataclasses or pydantic)
        │   │   ├── service.py   # pure functions / orchestration
        │   │   └── exceptions.py
        │   └── users/
        ├── infra/               # everything that touches the outside world
        │   ├── db/
        │   │   ├── session.py
        │   │   ├── models.py    # SQLAlchemy ORM models
        │   │   └── repositories/
        │   ├── redis/
        │   ├── http/            # outbound HTTP clients
        │   └── queue/
        └── workers/             # Celery/ARQ tasks, separate entrypoint
```

Three principles make this work:

1. **`domain/` knows nothing about FastAPI, SQLAlchemy, or Redis.** It contains business logic. You should be able to test it without spinning up a database. This is the single highest-leverage rule in this book.
2. **`infra/` contains every line of code that touches an external system.** When you need to swap Postgres for DynamoDB, or add a second cache layer, you change code here and nowhere else.
3. **`api/` is thin.** Endpoints validate input, call a domain function, format the response. Nothing else. If your endpoint is more than 30 lines, it's wrong.

### Why `src/` layout?

Without `src/`, your tests can accidentally import the in-tree code instead of the installed package, and you get bugs that disappear in CI. With `src/`, the package is only importable after `pip install -e .`, which means your local imports and your shipped package are always the same thing. This is the modern standard. There is no good reason to use the flat layout for a new project in 2026.

---

## 1.6 Dependency management with `uv`

There are three serious choices: `pip` + `pip-tools`, `poetry`, and `uv`. All three work. `uv` (from Astral, the Ruff people) is 10–100x faster, written in Rust, and is rapidly becoming the default. Use it.

```toml
# pyproject.toml
[project]
name = "my-service"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115",
    "uvicorn[standard]>=0.32",
    "sqlalchemy[asyncio]>=2.0",
    "asyncpg>=0.30",
    "pydantic>=2.9",
    "pydantic-settings>=2.6",
    "structlog>=24.4",
    "orjson>=3.10",
    "httpx>=0.28",
]

[dependency-groups]
dev = [
    "pytest>=8.3",
    "pytest-asyncio>=0.24",
    "ruff>=0.7",
    "mypy>=1.13",
    "pytest-cov>=6.0",
]

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.mypy]
strict = true
plugins = ["pydantic.mypy"]
```

Workflow:

```bash
uv sync                     # creates .venv, installs everything pinned
uv add fastapi              # adds to pyproject.toml + lockfile
uv run pytest               # runs in the venv without activating
uv lock --upgrade           # bump everything within constraints
```

`uv` produces a `uv.lock` file. **Commit it.** This is what gives you reproducible installs across dev, CI, and production.

---

## 1.7 Twelve-factor configuration

Every value that differs between environments — database URLs, API keys, feature flags, log levels — comes from environment variables. Not config files. Not hardcoded constants. Not a `if env == "prod":` block. Environment variables.

`pydantic-settings` makes this clean and validated:

```python
# src/my_service/config.py
from functools import lru_cache
from pydantic import Field, PostgresDsn, RedisDsn
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
        extra="ignore",
    )

    # App
    env: str = Field(default="dev")
    log_level: str = Field(default="INFO")
    service_name: str = Field(default="my-service")

    # Database
    database_url: PostgresDsn
    db_pool_size: int = 20
    db_max_overflow: int = 10
    db_pool_timeout_s: int = 30

    # Redis
    redis_url: RedisDsn

    # Outbound
    http_timeout_s: float = 5.0

    # Secrets — never log these
    jwt_secret: str
    stripe_api_key: str | None = None


@lru_cache
def get_settings() -> Settings:
    return Settings()  # type: ignore[call-arg]
```

Three details that matter and are easy to miss:

- **`@lru_cache` on `get_settings`.** Settings are read from the environment exactly once. This avoids reparsing on every request and makes settings effectively a singleton without using a global.
- **`PostgresDsn` and `RedisDsn`.** Pydantic validates the URL format on startup. If your `DATABASE_URL` is malformed, the app refuses to start instead of failing on the first query.
- **No defaults for secrets.** `jwt_secret` has no default, which means missing it crashes the app at boot. This is exactly what you want — better to crash on startup than to start serving requests with a known-bad config.

In FastAPI, inject settings as a dependency:

```python
from typing import Annotated
from fastapi import Depends
from .config import Settings, get_settings

SettingsDep = Annotated[Settings, Depends(get_settings)]

@app.get("/health")
async def health(settings: SettingsDep):
    return {"service": settings.service_name, "env": settings.env}
```

Why a dependency rather than `from .config import settings`? Because in tests you can override `get_settings` with a fixture that returns test settings, without monkey-patching globals. We'll cover this fully in Chapter 3.

---

## 1.8 Structured logging from day one

Plain-text logs are debug aids. Structured logs are queryable data. You will not regret setting this up on day one, and you will deeply regret retrofitting it.

The standard is JSON logs to stdout. A log shipper (Vector, Fluent Bit, Datadog agent) ingests them and forwards to your log backend (Datadog, CloudWatch, Loki, Elasticsearch). Inside the app, use `structlog`:

```python
# src/my_service/logging.py
import logging
import sys
import structlog
from .config import get_settings


def configure_logging() -> None:
    settings = get_settings()
    level = getattr(logging, settings.log_level.upper(), logging.INFO)

    timestamper = structlog.processors.TimeStamper(fmt="iso", utc=True)

    shared_processors: list[structlog.types.Processor] = [
        structlog.contextvars.merge_contextvars,
        structlog.processors.add_log_level,
        structlog.processors.StackInfoRenderer(),
        structlog.processors.format_exc_info,
        timestamper,
    ]

    if settings.env == "dev":
        renderer = structlog.dev.ConsoleRenderer(colors=True)
    else:
        renderer = structlog.processors.JSONRenderer()

    structlog.configure(
        processors=shared_processors + [renderer],
        wrapper_class=structlog.make_filtering_bound_logger(level),
        context_class=dict,
        logger_factory=structlog.PrintLoggerFactory(file=sys.stdout),
        cache_logger_on_first_use=True,
    )
```

Then in any module:

```python
import structlog
log = structlog.get_logger(__name__)

async def create_order(user_id: str, items: list[Item]):
    log.info("order.create.start", user_id=user_id, item_count=len(items))
    ...
    log.info("order.create.complete", order_id=order.id, total_cents=order.total)
```

Three habits to cement immediately:

1. **Log event names that are dotted, hierarchical, and searchable** (`order.create.start`). Not free-form sentences. You will grep these in production at 2 AM.
2. **Pass structured fields, never f-strings.** `log.info("user logged in", user_id=user_id)`, not `log.info(f"user {user_id} logged in")`. The former is queryable; the latter is a string.
3. **Bind a correlation ID at the start of every request.** Every log line within that request automatically carries it. Middleware:

```python
import uuid
import structlog
from starlette.middleware.base import BaseHTTPMiddleware

class CorrelationMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        corr_id = request.headers.get("x-request-id") or str(uuid.uuid4())
        structlog.contextvars.clear_contextvars()
        structlog.contextvars.bind_contextvars(
            request_id=corr_id,
            path=request.url.path,
            method=request.method,
        )
        response = await call_next(request)
        response.headers["x-request-id"] = corr_id
        return response
```

Now every log line emitted during a request — from any module, including ones called transitively — carries the same `request_id`. Tracing a single request through the system becomes a single Loki/Datadog query. This is the single highest-ROI thing in this chapter.

---

## 1.9 The traps

A few things that will bite you, listed plainly:

- **Calling sync code from an async handler without `to_thread`.** Looks fine in dev with one user. Catastrophic under load.
- **Using `requests` in async code.** `requests` is sync. Use `httpx.AsyncClient`. Same API.
- **Spawning unbounded `asyncio.create_task`.** Tasks not awaited can get garbage collected mid-flight, and you lose exceptions silently. Either keep a reference, use `asyncio.TaskGroup` (3.11+), or use a structured concurrency wrapper.
- **`print()` in production.** It's not captured by your structured logger and it's slow because it flushes line-buffered to stdout under a lock.
- **Mutating module-level mutable defaults.** `def f(x, items=[]):` — same list across all calls. You know this; the bug still ships every six months.
- **Reading `os.environ` outside `Settings`.** Now you have config in two places and a config bug that will not surface until production.

---

## 1.10 Go deeper

Reading:

- David Beazley, "Understanding the Python GIL" (PyCon talk) — the canonical explanation, still relevant.
- The `asyncio` source code, specifically `asyncio/base_events.py`. Read it once. The event loop is not magic.
- `structlog` documentation. The whole thing. It's short.

Exercise:

Build a tiny load tester *as a learning exercise*. A FastAPI app with three endpoints: `/sync-cpu` (computes a heavy hash inline), `/async-cpu` (same hash inline in an async handler — the wrong way), `/async-cpu-thread` (the same hash via `asyncio.to_thread`). Hit each with `hey -c 50 -n 500` (or `wrk`, or `k6`). Record p50/p99 latency for each. Now you'll *feel* in your hands what the GIL and the event loop actually do, and you will never write a CPU-blocking async handler again.

---

You now have the foundation: the runtime model, the decision framework, the project layout, the configuration story, and observable logging from line zero. Chapter 2 builds on this with type hints — not as documentation, but as a contract enforced by mypy and Pydantic that prevents an entire category of bugs from ever shipping.
