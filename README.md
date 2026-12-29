<h1>Yash Kamble</h1>

<p>
  <b>Software Engineering Student · Backend &amp; Systems</b><br>
  Seeking SDE Internships
</p>

<p>
  <a href="https://www.linkedin.com/in/yash-kamble-2135a8280/">LinkedIn</a> ·
  <a href="https://codolio.com/profile/anwenx">Codolio</a> ·
  <a href="mailto:yashkaamble1308@gmail.com">Email</a>
</p>

---

## About Me

I’m a B.Tech student in Electronics and Communication Engineering at IIIT Manipur (class of 2028), focused on backend and systems programming. I like building things from the ground up, such as storage engines and job queues, to understand how they work and how they fail.

## Featured Projects

### [QueueForge](https://github.com/anwenx/QueueForge) · Durable job queue
> Background job processing that handles retries and failures, with **zero runtime dependencies**.

- Job leases, exponential backoff and dead-lettering
- Idempotent enqueue to avoid duplicate jobs
- HTTP API, worker runtime and live dashboard

`Node.js` `SQLite` `REST API`

```mermaid
flowchart LR
    C[Client] -->|enqueue| A[HTTP API]
    A --> D[(SQLite)]
    W[Worker] -->|claim with lease| A
    W -->|ack| S[Succeeded]
    W -->|nack| R{Retries left?}
    R -->|yes, after backoff| D
    R -->|no| X[Dead-letter]
```

### [diskkv](https://github.com/anwenx/diskkv) · Embedded key-value store
> A Bitcask-style database built on an append-only log. A learning project, using only the Go standard library.

- In-memory index and ordered prefix scans
- CRC32 checksums and recovery from an incomplete final record
- Compaction through a temp file and atomic rename

`Go`

```mermaid
flowchart LR
    P[Put / Delete] -->|append record| L[(Append-only log)]
    P -->|update| I[In-memory index]
    G[Get] -->|look up key| I
    I -->|offset and size| L
    L -->|replay on open| I
    L -->|compaction| N[(New log with live records)]
```

### [FormaFlow](https://github.com/anwenx/formaflow) · Dynamic form engine *(in development)*
> Aims to turn natural-language input into structured form data.

- Designed around schema-driven, conditional forms
- Targets insurance and healthcare workflows

`TypeScript` `React` `Express`

## What Happens When Things Break

| Failure | Behaviour | Proof |
| --- | --- | --- |
| A QueueForge worker is killed mid-job | The lease expires and another worker retries the job | [Crash demo](https://github.com/anwenx/QueueForge/blob/main/examples/crash-demo.sh) |
| diskkv is left with a half-written last record | The record is cut off on the next open | [Recovery tests](https://github.com/anwenx/diskkv/blob/main/internal/storage/store_test.go) |
| A client resends a job with the same idempotency key | No duplicate job is created | [API test](https://github.com/anwenx/QueueForge/blob/main/test/server.test.js) |

## Experience

**Web Development Intern** · Axlero (Remote) · *Jul 2026 – Present*

## Technical Skills

| Area | Technologies |
| --- | --- |
| Languages | C++, Go, TypeScript, JavaScript |
| Backend | Node.js, Express, REST APIs |
| Frontend | React |
| Database | SQLite |
| Tools | Git, GitHub, Linux |

## Let’s Connect

I’m open to **software engineering internships**. The best way to reach me is [email](mailto:yashkaamble1308@gmail.com).
