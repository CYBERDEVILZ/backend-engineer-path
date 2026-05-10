# Introduction

You already know Python. You've built things in FastAPI. You can read a stack trace and write a REST endpoint without looking it up. The question this book answers is the next one:

> How do you build backends that companies trust with real money, real users, and real load?

There is a gap — large, frustrating, and rarely taught — between "can write working code" and "can be trusted to design the order pipeline at a company that loses money every minute it's down." This book is built to close that gap.

## What this book is not

It is not a Python tutorial. It is not a FastAPI tutorial. It will not explain `if`/`else`, list comprehensions, or what `async def` looks like. If you don't know something small, Google it — it will take you 30 seconds and you'll remember it forever.

It is also not a survey of every framework and library on PyPI. Surveys are the noise that crowds out understanding. This book is opinionated. Where there is a default that 90% of teams should pick, it tells you. Where the right answer is "it depends," it tells you what it depends on.

## What this book is

It is the curriculum I'd give a new hire on my team if my goal were to make them a senior backend engineer in 12 months. Every chapter is built around three questions:

1. **What problem does this solve?** No concept is introduced without the failure mode it prevents.
2. **What's the mental model?** The principle, not the syntax.
3. **What does production-grade code actually look like?** With timeouts, retries, error handling, and observability — not the omitted-for-clarity version.

## How to read it

Read Parts I and II in order — they are the foundation. After that, the book is a reference: you'll come back to chapters as the problems you're solving demand them. The capstone projects are how you prove to yourself that you've internalized the material. Don't skip them.

## The standard

A great backend engineer is not someone who has memorized every API. They are someone who can take an unfamiliar problem, decompose it into known patterns, choose between trade-offs with judgment, and ship something that won't wake them up at 3 AM. That's the person you're becoming.

Let's start.
