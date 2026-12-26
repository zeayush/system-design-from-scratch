# system-design-from-scratch

> Building every system from Alex Xu's *System Design Interview* (Vol. 1 & 2) from scratch, in Go and Rust.

### ▶ [Try it live — the Machine Room](https://system-design-from-scratch.pages.dev/)

Six chapters, playable in the browser. Overload a rate limiter, break a hash
ring, spam an ID generator, misspell at an autocomplete — and shorten a URL and
climb a leaderboard against live Go services.

| Panel | Runs |
|---|---|
| [1.4 Rate Limiter](https://system-design-from-scratch.pages.dev/#rate-limiter) · [1.5 Consistent Hashing](https://system-design-from-scratch.pages.dev/#hashing) · [1.7 Unique ID](https://system-design-from-scratch.pages.dev/#uid) | Go → WebAssembly, in your browser |
| [1.13 Search Autocomplete](https://system-design-from-scratch.pages.dev/#autocomplete) | Rust → WebAssembly, 50k-word corpus |
| [1.8 URL Shortener](https://system-design-from-scratch.pages.dev/#shortener) | Live service — Cloud Run + 2 Postgres shards + Redis |
| [2.10 Leaderboard](https://system-design-from-scratch.pages.dev/#leaderboard) | Live service — Redis sorted sets + Postgres, WebSocket push |

The 1.8 panel talks to a real deployment: consistent-hash routing across two
Neon shards, cache-aside through Upstash, and the chapter's own token-bucket
limiter on `/api`. It scales to zero, so the first request after an idle spell
wakes the container and the database — the panel warms it on scroll.

The 2.10 panel is a click race against other visitors: register under a name,
and each click is a point on daily, weekly and all-time boards, with rank
changes pushed over the service's WebSocket.

Each chapter lives in its own directory here as a **git submodule** pointing to a standalone implementation repo. Every chapter ships with tests, benchmarks, and notes on its design decisions.

---

## Repo Structure

```
system-design-from-scratch/
├── 1.4-Rate-Limiter/          → rate-limiter-go
├── 1.5-Consistent-Hashing/    → consistent-hashing-go · consistent-hash-rs
├── 1.7-Unique-ID-Generator/   → uid-generator-go · uid-generator-rs
├── 1.8-URL-Shortener/         → url-shortener-go
├── 1.13-Search-Autocomplete/  → autocomplete-rs
└── 2.10-Leaderboard/          → leaderboard-go
```

Clone with submodules:

```bash
git clone --recurse-submodules https://github.com/zeayush/system-design-from-scratch
```

Or, if already cloned:

```bash
git submodule update --init --recursive
```

---

## Volume 1 — System Design Interview

| Directory | Chapter | Implementation | Stack | Status |
|-----------|---------|----------------|-------|--------|
| [`1.4-Rate-Limiter`](1.4-Rate-Limiter/) | Ch. 4 — Rate Limiter | [rate-limiter-go](https://github.com/zeayush/rate-limiter-go) | Go | ✅ |
| [`1.5-Consistent-Hashing`](1.5-Consistent-Hashing/) | Ch. 5 — Consistent Hashing | [consistent-hashing-go](https://github.com/zeayush/consistent-hashing-go) · [consistent-hash-rs](https://github.com/zeayush/consistent-hash-rs) | Go · Rust | ✅ |
| `1.6-Key-Value-Store` | Ch. 6 — Key-Value Store | — | — | 🔜 |
| [`1.7-Unique-ID-Generator`](1.7-Unique-ID-Generator/) | Ch. 7 — Unique ID Generator | [uid-generator-go](https://github.com/zeayush/uid-generator-go) · [uid-generator-rs](https://github.com/zeayush/uid-generator-rs) | Go · Rust | ✅ |
| [`1.8-URL-Shortener`](1.8-URL-Shortener/) | Ch. 8 — URL Shortener | [url-shortener-go](https://github.com/zeayush/url-shortener-go) | Go | ✅ |
| `1.9-Web-Crawler` | Ch. 9 — Web Crawler | — | — | 🔜 |
| [`1.10-Notification-System`](1.10-Notification-System/) | Ch. 10 — Notification System | [notification-system-go](https://github.com/zeayush/notification-system-go) | Go | ✅ |
| `1.11-News-Feed` | Ch. 11 — News Feed System | — | — | 🔜 |
| `1.12-Chat-System` | Ch. 12 — Chat System | — | — | 🔜 |
| [`1.13-Search-Autocomplete`](1.13-Search-Autocomplete/) | Ch. 13 — Search Autocomplete | [autocomplete-rs](https://github.com/zeayush/autocomplete-rs) | Rust | ✅ |
| `1.14-YouTube` | Ch. 14 — YouTube | — | — | 🔜 |
| `1.15-Google-Drive` | Ch. 15 — Google Drive | — | — | 🔜 |

> Ch. 1–3 skipped (conceptual framework / estimation chapters, no implementation target).

---

## Volume 2 — System Design Interview: An Insider's Guide

| Directory | Chapter | Implementation | Stack | Status |
|-----------|---------|----------------|-------|--------|
| `2.1-Proximity-Service` | Ch. 1 — Proximity Service | — | — | 🔜 |
| `2.2-Nearby-Friends` | Ch. 2 — Nearby Friends | — | — | 🔜 |
| `2.3-Google-Maps` | Ch. 3 — Google Maps | — | — | 🔜 |
| `2.4-Message-Queue` | Ch. 4 — Distributed Message Queue | — | — | 🔜 |
| `2.5-Metrics-Monitoring` | Ch. 5 — Metrics Monitoring & Alerting | — | — | 🔜 |
| `2.6-Ad-Click-Aggregation` | Ch. 6 — Ad Click Event Aggregation | — | — | 🔜 |
| [`2.7-Hotel-Reservation`](2.7-Hotel-Reservation/) | Ch. 7 — Hotel Reservation System | [hotel-reservation-go](https://github.com/zeayush/hotel-reservation-go) | Go | ✅ |
| `2.8-Email-Service` | Ch. 8 — Distributed Email Service | — | — | 🔜 |
| `2.9-S3-Object-Storage` | Ch. 9 — S3-like Object Storage | — | — | 🔜 |
| [`2.10-Leaderboard`](2.10-Leaderboard/) | Ch. 10 — Real-time Gaming Leaderboard | [leaderboard-go](https://github.com/zeayush/leaderboard-go) | Go | ✅ |
| `2.11-Payment-System` | Ch. 11 — Payment System | — | — | 🔜 |
| `2.12-Digital-Wallet` | Ch. 12 — Digital Wallet | — | — | 🔜 |
| `2.13-Stock-Exchange` | Ch. 13 — Stock Exchange | — | — | 🔜 |

> CDN delivery skipped.

---

## What's Built

### Book 1 · Ch. 4 — Rate Limiter · [`rate-limiter-go`](https://github.com/zeayush/rate-limiter-go)

Rate limiting library in Go. Three algorithms (Fixed Window, Sliding Window Log, Token Bucket), two storage backends (in-memory + Redis), two middleware adapters (stdlib `net/http` + Gin), and Prometheus metrics, each behind an interface so the pieces swap independently.

**Key ideas implemented:** atomic Lua scripts to close the INCR/EXPIRE race, fallback to the in-memory store when Redis is unreachable, per-key limiting (IP / API key / user ID).

---

### Book 1 · Ch. 5 — Consistent Hashing · [`consistent-hashing-go`](https://github.com/zeayush/consistent-hashing-go) · [`consistent-hash-rs`](https://github.com/zeayush/consistent-hash-rs)

Virtual-node ring with weighted nodes, O(log n) lookup via binary search, automatic rebalancing on node add/remove, and thread-safe reads — implemented in both Go and Rust.

**Key ideas implemented:** virtual node replication factor, CRC32 hashing, `sync.RWMutex` / `RwLock` for read-heavy workloads, benchmark comparisons between language runtimes.

---

### Book 1 · Ch. 7 — Unique ID Generator · [`uid-generator-go`](https://github.com/zeayush/uid-generator-go) · [`uid-generator-rs`](https://github.com/zeayush/uid-generator-rs)

Snowflake-style 64-bit IDs (41-bit timestamp + 10-bit machine ID + 12-bit sequence) and ULID (48-bit timestamp + 80-bit randomness, lexicographically sortable) — implemented in both Go and Rust with configurable custom epochs.

**Key ideas implemented:** machine ID resolution from env var, hostname or IP, clock-skew guards, monotonic sequence overflow handling, zero-allocation hot path in Rust.

---

### Book 1 · Ch. 8 — URL Shortener · [`url-shortener-go`](https://github.com/zeayush/url-shortener-go)

Full service in Go: random 6-character Base-62 short codes, consistent-hash database sharding across Postgres shards, Redis read-through cache, click analytics with GeoIP, link expiry, and a Redis-backed token-bucket rate limiter baked in.

**Key ideas implemented:** Base-62 codes from `crypto/rand`, consistent-hash sharding (integrates Ch. 5), cache-aside pattern, GeoIP lookup, Dockerized multi-service stack.

---

### Book 1 · Ch. 10 — Notification System · [`notification-system-go`](https://github.com/zeayush/notification-system-go)

Multi-channel notification service in Go: push, email and SMS behind one API, with idempotent sends, retries, broadcasts, user preferences, versioned templates, delivery tracking, and a Go SDK. Postgres is the source of truth; Redis only holds the queue and can be wiped mid-broadcast without losing a message.

**Key ideas implemented:** delivery IDs enqueued only after the Postgres commit, with a sweeper that re-queues anything Redis lost, conditional claims with a 60 s lease and a fencing token, separate high-priority and bulk streams and worker pools so a one-time password never queues behind a broadcast, a circuit breaker per SMS provider with failover inside the same attempt. Delivery is at least once, not exactly once.

Benchmarks on an M1 laptop with simulated providers: accept-to-provider p99 for a high-priority email was 55.9ms idle and 74.7ms during a 200K-delivery broadcast. Deleting Redis in the middle of a 400K-delivery broadcast left 0 missing and 0 duplicates.

---

### Book 1 · Ch. 13 — Search Autocomplete · [`autocomplete-rs`](https://github.com/zeayush/autocomplete-rs)

Autocomplete engine in Rust: radix trie over bytes, top-K by frequency with a bounded min-heap, Levenshtein typo tolerance to 2 edits, multi-tenant namespaces, RocksDB persistence behind a write-behind batcher, served over axum.

**Key ideas implemented:** edge split/merge so no non-terminal node keeps a single child, `max_subtree_freq` cached per node so top-K skips any subtree that cannot beat the heap cutoff, one Levenshtein DP row carried down the walk and abandoned as soon as its minimum exceeds the budget (Hanov's method), writes queryable immediately from the in-memory trie while a background task coalesces up to 1000 ops or 50ms into one RocksDB `WriteBatch`.

Benchmarks on a 100K-term corpus: prefix search 270ns–16µs depending on prefix length, fuzzy search 326µs at budget 1 and 4.13ms at budget 2. The last is just under the 5ms target, which is why the HTTP layer caps `typo` at 2.

---

### Book 2 · Ch. 7 — Hotel Reservation System · [`hotel-reservation-go`](https://github.com/zeayush/hotel-reservation-go)

Hotel booking backend in Go that never sells a night past its capacity, with or without Redis. Covers 10-minute holds, refund policies, a waitlist, configurable overbooking, per-date rates, an availability cache kept in sync by Debezium, and sharding by hotel. Payments use a fake provider behind an interface.

**Key ideas implemented:** a version check on every write plus a Postgres `CHECK` constraint, so the Redis lock only queues guests and losing it is safe, one Lua script that locks every night of a stay or none, the reservation inserted before the inventory check so a racing retry gets the original back, the shard carried in every ID so routing needs no lookup table, guest messages sent through notification-system-go (integrates Vol. 1 Ch. 10).

Benchmarks on an M1 laptop, 500 simultaneous requests for 10 rooms: exactly 10 sold in every run. p99 was 2.21s with the Redis lock and 306ms on optimistic locking alone, because with the lock every guest queues, even those who will find the room gone.

---

### Book 2 · Ch. 10 — Real-time Gaming Leaderboard · [`leaderboard-go`](https://github.com/zeayush/leaderboard-go)

Real-time leaderboard service in Go — Redis sorted sets for O(log n) ranks, daily/weekly/all-time boards across global, regional and friends-only segments, percentile standings, and WebSocket push fanned out across every instance. Postgres holds the event log as the source of truth; Redis can be rebuilt from it at any time.

**Key ideas implemented:** one Lua script updates all six boards a score belongs to atomically, midnight resets by key naming plus `EXPIREAT` (no cron), ties broken by arrival time packed into the float64 score, outbox relay with `FOR UPDATE SKIP LOCKED` for when Redis is down, per-board dirty-marking so push cost stays flat under load, and writes rate-limited through rate-limiter-go (integrates Ch. 4).

Benchmarks at 1M players: rank read p99 2.0ms from Redis and 5.2ms through the HTTP API; score-to-push across instances p99 107ms.

---

## The Machine Room

`frontend/` is a single-page showroom where four of these chapters run **live in the browser**: the real libraries compiled to WebAssembly, not reimplementations. You can overload the rate limiter, kill a node on the hash ring, spam the ID generator, and type at an autocomplete backed by 50,000 English words with their Google web-corpus frequencies.

Ch. 8 and Vol. 2 Ch. 10 are the exceptions: they need Postgres and Redis, so they cannot run as WebAssembly. Their panels talk to the deployed services through same-origin proxies (`frontend/functions/api/` and `frontend/functions/lb/`). Ch. 13's write path — RocksDB batching, restart recovery, multi-tenancy — is out of the browser for the same reason; the panel demonstrates the query path only.

```bash
cd frontend
./build.sh                    # Go 1.22+; Rust + wasm-bindgen for 1.13
python3 -m http.server 8000   # wasm will not load over file://
```

See [`frontend/readme.txt`](frontend/readme.txt) for how the wasm shims are wired. No algorithm is implemented in that directory, and the chapter repos are consumed unmodified.

---

## Philosophy

- **Working code.** Every chapter is a tested codebase.
- **Benchmarks included.** Performance claims come with numbers.
- **Both Go and Rust.** Go for services and APIs. Rust for hot-path libraries where allocation cost matters.
- **Chapters build on each other.** The URL shortener shards with the consistent-hashing ring from Ch. 5 and rate-limits with Ch. 4.

---

## Running Anything

Each submodule repo is self-contained:

```bash
# Consistent hashing in Go
cd 1.5-Consistent-Hashing/consistent-hashing-go
go test ./...
go test -bench=. ./...
```

```bash
# UID generator in Rust
cd 1.7-Unique-ID-Generator/uid-generator-rs
cargo test
cargo bench
```

```bash
# URL shortener (Docker)
cd 1.8-URL-Shortener/url-shortener-go
docker compose up --build
```

```bash
# Search autocomplete in Rust
cd 1.13-Search-Autocomplete/autocomplete-rs
cargo test
cargo bench
```

```bash
# Leaderboard (Docker)
cd 2.10-Leaderboard/leaderboard-go
docker compose up --build
```

---

## Author

[@zeayush](https://github.com/zeayush)
