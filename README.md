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

I build desktop tools and collaborative apps. Two details I care about are easy to miss. In Dota Coach, you can review the seconds around an item choice. In SyncSpace, two people can move notes on the same board at once.

## Tools I use

**[Dota Coach](https://github.com/txltedxgod/DotaCoach)** · C# · WPF<br>
Review a match through the decisions you made. A Windows overlay suggests items and saves the moments around each decision.

**[SyncSpace](https://github.com/txltedxgod/syncspace-crdt)** · TypeScript<br>
Move a note on a shared board. A CRDT reconciles simultaneous edits, and a spatial index tracks what’s in view.

**[DocAssist](https://github.com/txltedxgod/docassist)** · Python · PostgreSQL<br>
Ask a question about a document and follow the answer back to the passage it came from.

## Search and infrastructure

**[RAG Fusion Engine](https://github.com/txltedxgod/rag-fusion-engine)** · Python<br>
Compare keyword and vector search results, combine their rankings and rerank the most relevant passages.

**[Zenith Gateway](https://github.com/txltedxgod/zenith-gateway)** · Rust<br>
Route HTTP requests through a gateway that checks permissions and limits traffic before forwarding each request.

**[TurboKV](https://github.com/txltedxgod/turbokv)** · C++<br>
A key-value store that keeps data in memory and replays its write log after a restart.
