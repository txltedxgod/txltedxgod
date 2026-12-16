<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner.svg" width="100%" alt="txltedxgod. — Software &amp; systems engineer" />
  </picture>
</div>

<p align="center">
  <a href="https://prosefy.me/">prosefy.me</a> ·
  <a href="https://t.me/seocry">Telegram</a> ·
  <a href="https://github.com/txltedxgod?tab=repositories">Repositories</a> ·
  <a href="README.uk.md">Українська</a>
</p>

---

I’m **txltedxgod**. I build tools for people and the systems behind them — from collaborative web apps and Windows overlays to search engines, storage servers, and API gateways.

I like working on both sides of the screen. A shared whiteboard is a good example: I care about how a note feels under the cursor when you drag it, and what happens underneath when two people edit the same object at the same time. That curiosity is what connects my work across Python, Rust, C++, TypeScript, and C#.

## Selected work

### [DotaCoach](https://github.com/txltedxgod/DotaCoach)
A lightweight Windows companion and WPF overlay for Dota 2. It listens to Valve's local Game State Integration (GSI) HTTP payloads to surface contextual item builds, lane alerts, and post-match timeline reviews without reading game memory.

### [SyncSpace](https://github.com/txltedxgod/syncspace-crdt)
A real-time collaborative infinite canvas in TypeScript. Concurrent edits converge deterministically via a Last-Write-Wins Element-Set CRDT with Lamport timestamps, paired with QuadTree spatial indexing for smooth viewport queries.

### [Lumi](https://github.com/txltedxgod/lumi)
A personal habit and goal tracker built with zero external runtime dependencies in HTML, CSS, and ES6 modules. Tracks streaks, heatmaps, and inline SVG progress rings locally in `localStorage` with light and dark themes.

### [DocAssist](https://github.com/txltedxgod/docassist)
An asynchronous RAG assistant over personal documents built with FastAPI, SQLAlchemy 2.0, and PostgreSQL `pgvector`. Features background chunk ingestion, Server-Sent Events (SSE) token streaming with source citations, and an `aiogram` Telegram bot sharing the same backend.

### [Zenith Gateway](https://github.com/txltedxgod/zenith-gateway)
An asynchronous HTTP API gateway and WAF in Rust using Tokio and Axum. Implements lock-free rate limiting via atomic compare-and-swap token buckets alongside JWT RBAC policy checks.

### [RAG Fusion Engine](https://github.com/txltedxgod/rag-fusion-engine)
A hybrid retrieval pipeline in Python combining dense embeddings and Okapi BM25+ lexical search through Reciprocal Rank Fusion (`1 / (k + rank)`), multi-query expansion, and cross-encoder reranking.

### [TurboKV](https://github.com/txltedxgod/turbokv)
An in-memory key-value store in C++17 with TTL expiration, a custom length-prefixed TCP protocol, and a binary Write-Ahead Log (`SET` / `DEL` / `CLEAR`) replayed on startup for crash recovery.

---

<p align="center">
  <sub>txltedxgod. · <a href="https://prosefy.me/">prosefy.me</a></sub>
</p>
