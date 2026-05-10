# The Backend Engineer's Path

> A no-fluff curriculum for becoming a backend engineer who can be dropped into a Netflix, Stripe, or Google team and ship within a week.

This is not a Python tutorial. You already know Python and FastAPI. This curriculum is about the things that separate a competent developer from a backend engineer companies fight to hire: **how systems actually behave under load, why decisions are made, and what to reach for when the easy answer is wrong.**

---

## How this book is structured

Every chapter follows the same shape:

1. **The problem** — the real-world pain that motivated the topic. No concept is introduced without justifying why it exists.
2. **The mental model** — the underlying principle, distilled. Diagrams where they earn their space.
3. **Code that ships** — production-grade snippets with the boring-but-critical bits (timeouts, retries, error handling) included, not omitted "for clarity."
4. **The traps** — what breaks, what surprises you, what only shows up at 3 AM.
5. **Go deeper** — curated reading and an exercise. Not a quiz. A small thing to build.

Capstone projects are not "build a TODO app." They are scaled-down versions of systems you'd find in a real engineering org: live order tracking, a URL shortener at bit.ly scale, an analytics pipeline, a RAG service, and a multi-tenant SaaS backend.

---

## Part I — Foundations of Production Python

### Chapter 1. The Python Runtime, Honestly
- The GIL: what it actually is, what it actually blocks
- Sync vs threaded vs async vs multiprocess — a decision tree
- Why `asyncio` won't make CPU-bound code faster
- Event loop internals (just enough to debug them)
- The cost of context switching, the cost of a coroutine
- Project layout that scales past 50k lines (`src/` layout, why)
- Dependency management with `uv` (and why pip-tools/poetry are fine but `uv` is the new normal)
- Twelve-factor configuration, secrets, and `pydantic-settings`
- Structured logging from day one (`structlog`, JSON logs, correlation IDs)

### Chapter 2. Type Hints as a Contract
- Why typing is a runtime tool, not just an editor toy
- `mypy` in strict mode — and how to introduce it to a legacy codebase
- Pydantic v2 internals (it's Rust now — what that means)
- `TypedDict`, `Protocol`, `Literal`, `NewType` — when each is the right hammer
- `Annotated` and the FastAPI ecosystem's secret weapon

### Chapter 3. FastAPI Beyond the Tutorial
- The dependency injection system, deeply
  - `Depends`, `Annotated[X, Depends(...)]`
  - Sub-dependencies and the resolution graph
  - **Why `yield` works the way it does** — the dependency is a generator; FastAPI runs the pre-yield code, hands the value to your handler, and runs the post-yield code (cleanup, commit/rollback) after the response is built. This is how you get transaction-per-request without a context manager in every endpoint.
  - Dependency scopes, caching, and the `use_cache` flag
- Middleware vs dependencies — they look similar; they're not
- Lifespan events: connection pools, warm-up, graceful shutdown
- Background tasks vs real task queues (and when each is wrong)
- Custom exception handlers and the error contract
- ORJSON, response models, and the cost of Pydantic serialization
- Async testing with `httpx.AsyncClient` and `pytest-asyncio`

---

## Part II — The Data Layer

### Chapter 4. Choosing a Database (Without the Hype)
- A decision framework: shape of data, access patterns, consistency needs, scale
- PostgreSQL as the default and what would make you choose otherwise
- When NoSQL is correct (and when it's a footgun): DynamoDB, MongoDB, Cassandra, ScyllaDB
- Time-series (TimescaleDB, InfluxDB), search (Elasticsearch, Meilisearch), graph (Neo4j)
- Vector stores (`pgvector` first, dedicated stores when)

### Chapter 5. PostgreSQL for Backend Engineers
- MVCC, vacuum, dead tuples — the things that bite you in production
- Indexes: B-tree, hash, GIN, GiST, BRIN — when each wins
- `EXPLAIN ANALYZE`, the query planner, statistics
- Transactions, isolation levels, row-level locks vs advisory locks
- `LISTEN/NOTIFY`, `JSONB`, full-text search, range types
- Partitioning, logical replication, read replicas

### Chapter 6. The ORM Layer Done Right
- SQLAlchemy 2.0 async — the modern API, not the legacy one
- Sessions, units of work, identity maps
- The N+1 problem and the eager-loading toolkit (`selectinload`, `joinedload`)
- Repository pattern: when it helps, when it's overengineering
- Raw SQL when the ORM is in your way
- Alembic migrations: writing reversible, online-safe migrations

### Chapter 7. Connection Pooling and the Database is Not Free
- Why opening a connection is expensive (TCP, TLS, auth, backend fork)
- `asyncpg` pools, SQLAlchemy pool tuning
- PgBouncer (transaction mode vs session mode — and what breaks in transaction mode)
- The "thundering herd" of connections at deploy time
- Connection limits at AWS RDS / Cloud SQL — you will hit them

### Chapter 8. Redis: Cache, Queue, Pub/Sub, Coordinator
- Redis data structures (and which one solves your problem)
- Caching patterns: read-through, write-through, write-behind
- Cache stampede, the dogpile, and `redis-lock` / `aiocache`
- Distributed locks done right (Redlock, and why some experts say Redlock is broken)
- Rate limiting algorithms: token bucket, leaky bucket, sliding window — implemented in Redis
- Pub/Sub vs Streams — when to choose each

---

## Part III — Asynchronous Architecture

### Chapter 9. Task Queues at Scale
- Celery, RQ, Dramatiq, ARQ — honest comparison
- Idempotency keys: the only way to safely retry
- Dead letter queues, exponential backoff, jitter
- The transactional outbox pattern
- Scheduling: cron-like vs leader-elected scheduler

### Chapter 10. Event-Driven Architectures
- Kafka, RabbitMQ, NATS, AWS SQS+SNS — when each is the right answer
- At-least-once vs exactly-once vs at-most-once
- Event sourcing, CQRS — the real cost
- Saga pattern (orchestration vs choreography)
- Schema evolution and the contract problem

### Chapter 11. Real-Time: WebSockets, SSE, gRPC streams
- WebSocket lifecycle and the scaling problem (sticky sessions, Redis pub/sub fan-out)
- Server-Sent Events — when this is enough and why it often is
- gRPC bidirectional streaming
- Backpressure, slow consumers, dropped connections

---

## Part IV — API Design

### Chapter 12. REST, Done Properly
- Resource modeling, URL design, idempotency
- Cursor vs offset pagination (offset is wrong at scale)
- Filtering, sorting, sparse fieldsets
- Versioning: URL, header, content negotiation — with trade-offs
- HTTP status codes engineers actually use

### Chapter 13. Authentication and Authorization
- Sessions vs tokens — the real trade-offs
- JWT: what it's good at, what people misuse it for
- OAuth2 / OIDC — the flows and which you'll actually implement
- API keys (still the right answer for B2B)
- RBAC, ABAC, ReBAC (Zanzibar-style)
- The principle of least privilege at the data layer

### Chapter 14. gRPC and GraphQL — When and Why
- gRPC for internal service-to-service
- GraphQL: solving the over-fetching problem, creating the N+1 problem
- The dataloader pattern

---

## Part V — Performance

### Chapter 15. Profiling and Measuring
- `py-spy`, `scalene`, flame graphs
- Latency vs throughput — they're different problems
- The p50/p95/p99/p999 mental shift
- Load testing with `k6` and `locust`
- Why benchmarks lie

### Chapter 16. Making Python Fast
- Where Python is actually slow (and where it isn't)
- ORJSON, msgspec, picking the right serializer
- `uvloop` and what it actually does
- Caching layers: in-process, Redis, CDN
- When to drop into Rust (PyO3) or C — and when not to

---

## Part VI — Observability

### Chapter 17. The Three Pillars
- Structured logging at scale (correlation IDs, log levels that mean something)
- Metrics with Prometheus, dashboards with Grafana
- The RED method (Rate, Errors, Duration) and the USE method (Utilization, Saturation, Errors)
- SLI / SLO / SLA — and how to actually pick them

### Chapter 18. Distributed Tracing with OpenTelemetry
- Spans, traces, context propagation
- Auto-instrumentation vs manual
- Jaeger, Tempo, Honeycomb — visualizing traces
- Sampling strategies (head-based vs tail-based)

### Chapter 19. Errors and Alerting
- Sentry integration done right
- Alerting on symptoms, not causes
- On-call hygiene and runbooks

---

## Part VII — Resilience

### Chapter 20. Failure is the Default
- Timeouts everywhere — every network call, no exceptions
- Retries with exponential backoff and jitter
- Circuit breakers (`pybreaker`, or rolling your own)
- Bulkheads and resource isolation
- Graceful degradation patterns

### Chapter 21. Health Checks and Deploys
- Liveness vs readiness vs startup probes
- Zero-downtime deploys with FastAPI + Gunicorn/Uvicorn
- Database migration safety: expand-contract pattern
- Feature flags (LaunchDarkly, Unleash, or homegrown)

---

## Part VIII — Production Infrastructure

### Chapter 22. Containers and Orchestration
- Dockerfile patterns: multi-stage, distroless, BuildKit
- Image size matters — and how to actually shrink it
- Docker Compose for local-prod parity
- Kubernetes essentials for backend engineers (Pods, Services, Deployments, ConfigMaps, Secrets, HPA)
- When you don't need Kubernetes (most of the time)

### Chapter 23. CI/CD That You Can Trust
- The pipeline as a contract
- Test pyramids: unit, integration, contract, end-to-end
- Blue-green, canary, rolling deploys
- Database migrations in CI

---

## Part IX — System Design Building Blocks

### Chapter 24. The Concepts You'll Be Asked About
- CAP, PACELC — and what they really constrain
- Sharding: range, hash, directory; resharding
- Consistent hashing
- Replication: leader-follower, leaderless, multi-leader
- Quorum reads/writes
- Bloom filters, HyperLogLog, count-min sketch — when probabilistic data structures earn their keep
- Rate limiting algorithms compared

### Chapter 25. Designing for Scale
- The back-of-the-envelope toolkit (latency numbers every engineer should know)
- Stateless vs stateful services
- Read-heavy vs write-heavy systems
- Hot keys and how to fix them
- Geographic distribution and edge

---

## Part X — Security

### Chapter 26. The OWASP Top 10, Concretely
- Injection (SQL, command, prompt)
- Broken auth and session management
- Sensitive data exposure
- XXE, SSRF, and what they mean in a backend
- The supply chain (dependency scanning, SBOMs)

### Chapter 27. Secrets, TLS, and the Boring Stuff That Saves You
- Vault, AWS Secrets Manager, Doppler
- mTLS for service-to-service
- Audit logging that holds up in a compliance review

---

## Part XI — AI in the Backend

### Chapter 28. LLM Integration Patterns
- The streaming response pattern with FastAPI + SSE
- Token budgets, retries, timeouts (LLM APIs fail more than you think)
- Cost-aware routing (cheap model first, escalate)
- Output validation with Pydantic + structured outputs

### Chapter 29. RAG Architecture
- Embeddings, chunking, the choices that actually matter
- `pgvector` deep dive (HNSW vs IVFFlat)
- Hybrid search (BM25 + vector)
- Re-ranking and why your first retrieval was wrong

### Chapter 30. Agents in Production
- Tool use, function calling
- The control loop (reason → act → observe)
- Guardrails, sandboxing, cost caps
- Tracing and debugging non-deterministic systems

---

## Capstone Projects

These are not toys. Each is a scaled-down version of a system you'd actually find in a real engineering org. You'll build them after the relevant chapters, and each one forces you to make trade-offs.

### Project 1 — Live Order Tracking (post-Chapter 11)
A Swiggy/DoorDash-style live tracking backend. Ingests GPS pings from drivers, fans them out to subscribed customers via WebSocket, persists to TimescaleDB, exposes geospatial queries (PostGIS). You'll touch: WebSockets, Redis pub/sub for fan-out, TimescaleDB hypertables, PostGIS, backpressure handling.

### Project 2 — URL Shortener at Scale (post-Chapter 16)
The classic system design interview, built for real. 10k writes/sec, 100k reads/sec target. You'll touch: write path optimization, multi-tier caching, sharding strategy, base62 encoding, CDN patterns, analytics pipeline.

### Project 3 — Real-Time Analytics Pipeline (post-Chapter 19)
Ingest events at scale, aggregate them in real time, serve dashboards. You'll touch: Kafka, ClickHouse or TimescaleDB continuous aggregates, OpenTelemetry across services, dashboarding.

### Project 4 — RAG Document Search (post-Chapter 29)
Semantic search over a corpus of PDFs/docs with citations. You'll touch: pgvector, hybrid search, re-ranking, streaming LLM responses, evaluation harness.

### Project 5 — Multi-Tenant SaaS Backend (post-Chapter 30)
A multi-tenant API with per-tenant rate limiting, RBAC, audit logging, billing hooks, an admin agent that can answer ops questions about the system. You'll touch: tenant isolation strategies (schema-per-tenant vs row-level), RLS in Postgres, observability per tenant, an embedded LLM agent.

---

## How to use this book

- **Read sequentially through Part I and II.** They are foundational.
- **Skim Part III–IV and return as projects demand.** You'll learn it deeper by building.
- **Treat Parts V–X as reference.** You'll come back to them when you hit the relevant problem in production.
- **Build the capstones.** Reading without building is the single biggest reason people stall at "intermediate."

The goal is not to memorize. The goal is to know **what exists, what trade-offs it makes, and where to look when you need it.** A great backend engineer is not someone who has memorized every API; it's someone who can decompose a novel problem into known patterns and apply them with judgment.

Let's begin.
