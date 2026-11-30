# Performance / Benchmarks

Four workloads, nine frameworks, one worker on one dedicated core each. Every app, the
harness, and the full methodology are public at
[api-benchmarks](https://github.com/RogerThomas/api-benchmarks).

**TL;DR:** jero is the fastest Python framework on all four workloads, by 1.02× to
1.27× over Django Bolt and 1.28× to 4.5× over BlackSheep, Litestar, and FastAPI. Per
core, it beats Go's Gin on all four and is the fastest of all nine on two of them;
only Bun's Elysia is faster, on the pure framework path and the outbound hop.

<p align="center">
  <img src="assets/bench-grid.svg" alt="Benchmark results: jero is the fastest Python framework across all four workloads" width="820">
</p>

Each panel is scaled to its own fastest framework; the labels show absolute throughput.

## Setup

| Setting         | Value                                                             |
| :-------------- | :---------------------------------------------------------------- |
| Machine         | Amazon EC2 `c9g.2xlarge` spot, eu-central-1, one framework at a time |
| Machine specs   | AWS Graviton5 (arm64), 8 vCPUs (physical cores, no SMT), 16 GiB   |
| CPU             | 1 dedicated core per framework (cpuset affinity)                  |
| Workers         | 1 (Gin at `GOMAXPROCS=1`, Go's own default on one core; Django Bolt at `--processes 1`) |
| Spring Boot     | Tomcat with virtual threads, JVM defaults (no heap flags)         |
| Load generator  | wrk 4.2.0, 2 threads on 2 dedicated cores                         |
| Concurrency     | 128 connections, closed loop                                      |
| Duration        | 60s per attempt, after an untimed 3s warm-up                      |
| Best-of-N       | 3 attempts, highest throughput kept                               |
| Python          | 3.15.2 (uv's standalone CPython, every Python framework)          |
| Python server   | [peregrine](https://pypi.org/project/peregrine-server/) 1.2.0 + uvloop (Flask via peregrine WSGI; Django Bolt ships its own Rust server) |
| Outbound client | lothc 0.4.1 (native transport) for every Python framework         |
| Database driver | fastpg for the async Python fleet; psycopg for sync Flask         |
| Pools           | 64 connections per framework, database and outbound HTTP alike    |
| Versions        | jero 0.4.1, Django Bolt 0.13.0, FastAPI 0.165.0                   |
| Run             | [`20261130T122942`](https://github.com/RogerThomas/api-benchmarks/tree/main/reports/20261130T122942), all nine frameworks, api-benchmarks commit `b35266e` |

- **Correctness first.** Every framework passed a 100-request body check before load
  and returned 100% expected statuses under it.
- **Shared libraries.** Every Python framework uses the same HTTP client (lothc) and JWT
  decoder (ryjwt), and every async one the same Postgres driver (fastpg; Django Bolt
  included, bypassing Django's ORM; sync Flask uses psycopg). jero's author wrote all three, and this benchmark.
  Python-vs-Python results compare the frameworks; Python against Go, Java, or Bun also
  reflects these libraries against each language's usual ones.
- **Native code.** The Python stacks do their JSON, JWT, database, and HTTP-client work
  in C and Rust extensions; Gin uses `encoding/json`, golang-jwt, and pgx.
- **Otherwise idiomatic.** The differences between apps are listed under "Known,
  intended differences" in the [api-benchmarks README](https://github.com/RogerThomas/api-benchmarks#readme).
- **Latency is under full load** (128 connections, closed loop), where tails run
  optimistic.

## Results

`req/s` higher is better; `mean` and `p99` lower is better.

### 1. `GET /info`: the pure framework path

Route, build a typed JSON response with a custom header, encode. No I/O.

| Framework            | req/s      | mean       | p99        | vs jero   |
| :------------------- | :--------- | :--------- | :--------- | :-------- |
| elysia *(Bun)*       | 153.3k     | 0.83ms     | 1.35ms     | 1.54×     |
| **jero**             | **99.6k**  | **1.28ms** | **1.32ms** | **1.00×** |
| django-bolt          | 91.7k      | 1.39ms     | 1.42ms     | 0.92×     |
| gin *(Go)*           | 85.6k      | 1.50ms     | 3.41ms     | 0.86×     |
| blacksheep           | 78.0k      | 1.63ms     | 1.68ms     | 0.78×     |
| litestar             | 50.2k      | 2.53ms     | 2.59ms     | 0.50×     |
| spring-boot *(Java)* | 40.9k      | 3.12ms     | 4.94ms     | 0.41×     |
| fastapi              | 31.5k      | 4.04ms     | 4.09ms     | 0.32×     |
| flask                | 27.9k      | 4.58ms     | 4.71ms     | 0.28×     |

### 2. `POST /movies`: JWT auth and body validation

JWT auth, decode and validate a five-field body, return it with a new id, `201`. No I/O.

| Framework            | req/s      | mean       | p99        | vs jero   |
| :------------------- | :--------- | :--------- | :--------- | :-------- |
| **jero**             | **83.8k**  | **1.51ms** | **1.57ms** | **1.00×** |
| django-bolt          | 82.3k      | 1.55ms     | 1.59ms     | 0.98×     |
| gin *(Go)*           | 52.5k      | 2.44ms     | 5.19ms     | 0.63×     |
| elysia *(Bun)*       | 49.8k      | 2.56ms     | 4.59ms     | 0.59×     |
| blacksheep           | 35.5k      | 3.59ms     | 3.65ms     | 0.42×     |
| litestar             | 28.6k      | 4.45ms     | 4.54ms     | 0.34×     |
| spring-boot *(Java)* | 27.0k      | 4.73ms     | 7.21ms     | 0.32×     |
| flask                | 21.0k      | 6.09ms     | 6.24ms     | 0.25×     |
| fastapi              | 18.8k      | 6.80ms     | 6.89ms     | 0.22×     |

### 3. `GET /catalog`: the outbound hop

An authenticated call to a Rust upstream, decoded into a typed model and returned.

| Framework            | req/s      | mean       | p99        | vs jero   |
| :------------------- | :--------- | :--------- | :--------- | :-------- |
| elysia *(Bun)*       | 55.0k      | 2.32ms     | 3.79ms     | 1.07×     |
| **jero**             | **51.6k**  | **2.47ms** | **2.67ms** | **1.00×** |
| django-bolt          | 41.8k      | 3.06ms     | 4.04ms     | 0.81×     |
| blacksheep           | 32.9k      | 3.87ms     | 4.14ms     | 0.64×     |
| gin *(Go)*           | 31.6k      | 4.05ms     | 7.49ms     | 0.61×     |
| litestar             | 26.9k      | 4.76ms     | 8.35ms     | 0.52×     |
| spring-boot *(Java)* | 19.5k      | 6.56ms     | 10.29ms    | 0.38×     |
| flask                | 17.3k      | 7.40ms     | 7.73ms     | 0.33×     |
| fastapi              | 16.5k      | 7.79ms     | 17.75ms    | 0.32×     |

Elysia relays the upstream JSON without decoding it into a typed model.

### 4. `GET /users/me`: the database read

JWT auth, then one Postgres row by the token's subject. Gin, Elysia, and Spring Boot use
their native drivers.

| Framework            | req/s      | mean       | p99        | vs jero   |
| :------------------- | :--------- | :--------- | :--------- | :-------- |
| **jero**             | **47.0k**  | **2.72ms** | **3.25ms** | **1.00×** |
| django-bolt          | 37.1k      | 3.45ms     | 4.15ms     | 0.79×     |
| gin *(Go)*           | 36.1k      | 3.56ms     | 7.85ms     | 0.77×     |
| elysia *(Bun)*       | 34.1k      | 3.75ms     | 7.20ms     | 0.73×     |
| blacksheep           | 31.0k      | 4.12ms     | 5.26ms     | 0.66×     |
| litestar             | 21.6k      | 5.93ms     | 8.54ms     | 0.46×     |
| spring-boot *(Java)* | 20.2k      | 6.32ms     | 10.16ms    | 0.43×     |
| fastapi              | 14.0k      | 9.15ms     | 19.74ms    | 0.30×     |
| flask                | 9.7k       | 13.16ms    | 14.64ms    | 0.21×     |

## Caveats

- **Only one core was measured.** Go and the JVM scale across cores inside one
  process; Python and Bun add processes, each with its own memory (~40–79M per Python
  worker here, against Gin's ~10–29M).
- **Spring Boot ran on JVM defaults** at ~616–680M resident; a tuned footprint was not
  measured.
- **A benchmark is not your app.** Fixed payloads on an idle host. Measure the workload
  you care about.

## What middleware and CORS cost

[Middleware](guide/middleware.md) and [CORS](guide/cors.md) compile at wiring, so routes
they don't cover pay nothing. Relative cost on the in-process hot-path harness
(`bench.py`'s POST-echo shape, ~1.3µs/request baseline; in-process numbers exaggerate
deltas compared with a real server):

| configuration | relative cost |
| :-- | :-- |
| no middleware, no CORS | 1.00× |
| wildcard CORS / a constant `response_headers` block | ~1.02× |
| origin allow-list CORS | ~1.15× |
| on-scope `intercept` (falling through) | ~1.4× |
| `observe` | ~1.6× |
| `response_headers` method | ~1.9× |

For contrast, one onion-style ASGI wrapper appending a single constant CORS pair costs
~1.3× on every request.

## Measure it yourself

One script runs jero, Litestar, BlackSheep, and FastAPI **in-process as bare ASGI
callables** (no server, no sockets) against a hand-rolled raw ASGI app doing the same
work, the ceiling for that work. With no server in the loop the gaps run far wider than in
the tables above, so read each framework's distance from `raw`, not its throughput.

```bash
curl -LsSf https://raw.githubusercontent.com/RogerThomas/jero/main/benchmarks/micro_bench.py | uv run -
```

The source is below; save it as `micro_bench.py` and `uv run micro_bench.py` to run it
locally.

```python
--8<-- "benchmarks/micro_bench.py"
```
