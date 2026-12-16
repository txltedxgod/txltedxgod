<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner.svg" width="100%" alt="txltedxgod. — Software & systems engineer" />
  </picture>
</div>

<p align="center">
  <a href="https://prosefy.me/">prosefy.me</a> ·
  <a href="https://t.me/seocry">Telegram</a> ·
  <a href="https://github.com/txltedxgod?tab=repositories">Repositories</a> ·
  <a href="README.uk.md">Українська</a>
</p>

---

I build backend services, retrieval pipelines, and desktop or web tools in Python, Rust, C++, TypeScript, and C#. My work spans from low-level storage engines and API gateways to document assistants and interactive user applications.

## Selected work

| Project | Focus | Task & technical detail |
| :--- | :--- | :--- |
| **[DotaCoach](https://github.com/txltedxgod/DotaCoach)** | Desktop · C# / WPF | Real-time Windows overlay for Dota 2 that reads match state over local Game State Integration (GSI) HTTP payloads and suggests contextual item builds without reading game memory. |
| **[syncspace-crdt](https://github.com/txltedxgod/syncspace-crdt)** | Real-time · TypeScript | Collaborative infinite canvas where concurrent edits converge using a Last-Write-Wins Element-Set CRDT with Lamport clocks and QuadTree spatial indexing. |
| **[docassist](https://github.com/txltedxgod/docassist)** | Applied AI · Python | Asynchronous document RAG service over PostgreSQL `pgvector` with background chunk ingestion, Server-Sent Events streaming, and an `aiogram` Telegram interface sharing the same API. |
| **[zenith-gateway](https://github.com/txltedxgod/zenith-gateway)** | Systems · Rust | HTTP API gateway and WAF built on Tokio and Axum using atomic compare-and-swap token buckets for lock-free rate limiting alongside JWT verification. |
| **[rag-fusion-engine](https://github.com/txltedxgod/rag-fusion-engine)** | Retrieval · Python | Hybrid search pipeline combining dense vectors and Okapi BM25+ via Reciprocal Rank Fusion (`1 / (k + rank)`) with multi-query expansion and reranking. |
| **[turbokv](https://github.com/txltedxgod/turbokv)** | Storage · C++17 | In-memory key-value server with TTL expiration, custom TCP framing, and a binary Write-Ahead Log (`SET` / `DEL` / `CLEAR`) replayed on startup for crash recovery. |
| **[lumi](https://github.com/txltedxgod/lumi)** | Frontend · Vanilla JS | Zero-dependency habit and goal tracker in plain HTML, CSS, and ES6 modules using `localStorage`, inline SVG progress rings, and light/dark themes. |

## How the projects differ

- **Systems & storage (`turbokv`, `zenith-gateway`)** focus on predictable memory, concurrency primitives, and protocol-level control in C++17 and Rust.
- **Applied AI (`docassist`, `rag-fusion-engine`)** focus on document chunking, hybrid ranking, and streaming responses over FastAPI and `pgvector`.
- **Interactive apps (`DotaCoach`, `syncspace-crdt`, `lumi`)** focus on responsive user interfaces, local state synchronization, and clean visual ergonomics across desktop and browser.

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/github-contribution-grid-snake.svg" />
    <img alt="Contribution activity grid" src="assets/github-contribution-grid-snake.svg" width="100%" />
  </picture>
</div>

<p align="center">
  <sub>txltedxgod. · <a href="https://prosefy.me/">prosefy.me</a></sub>
</p>
