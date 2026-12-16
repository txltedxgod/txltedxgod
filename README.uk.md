<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner.svg" width="100%" alt="txltedxgod. — Інженер програмного забезпечення та систем" />
  </picture>
</div>

<p align="center">
  <a href="https://prosefy.me/">prosefy.me</a> ·
  <a href="https://t.me/seocry">Telegram</a> ·
  <a href="https://github.com/txltedxgod?tab=repositories">Репозиторії</a> ·
  <a href="README.md">English</a>
</p>

---

Я розробляю бекенд-сервіси, пошукові RAG-пайплайни, а також десктопні й веб-інструменти на Python, Rust, C++, TypeScript та C#. У моїх проєктах поєднуються низькорівневі сховища й мережеві шлюзи, сервіси роботи з документами та прикладні інтерфейси.

## Вибрані проєкти

| Проєкт | Напрям | Завдання та технічна деталь |
| :--- | :--- | :--- |
| **[DotaCoach](https://github.com/txltedxgod/DotaCoach)** | Десктоп · C# / WPF | Оверлей для Windows у Dota 2, що отримує стан матчу через локальний HTTP-протокол Game State Integration (GSI) і підказує збірки без читання пам'яті гри. |
| **[syncspace-crdt](https://github.com/txltedxgod/syncspace-crdt)** | Real-time · TypeScript | Спільне нескінченне полотно, де одночасні правки зводяться через LWW-Element-Set CRDT із логічним годинником Лампорта та просторовим індексом QuadTree. |
| **[docassist](https://github.com/txltedxgod/docassist)** | Прикладний AI · Python | Асинхронний RAG-асистент над PostgreSQL `pgvector` із фоновою індексацією документів, SSE-стрімінгом відповідей і Telegram-інтерфейсом на `aiogram`. |
| **[zenith-gateway](https://github.com/txltedxgod/zenith-gateway)** | Системи · Rust | API-шлюз і WAF на Tokio та Axum, що використовує lock-free token bucket на атомарних операціях compare-and-swap разом із перевіркою JWT. |
| **[rag-fusion-engine](https://github.com/txltedxgod/rag-fusion-engine)** | Пошук · Python | Гібридний пошуковий пайплайн, який поєднує векторний пошук і Okapi BM25+ через Reciprocal Rank Fusion (`1 / (k + rank)`) із переранжуванням. |
| **[turbokv](https://github.com/txltedxgod/turbokv)** | Сховища · C++17 | In-memory key-value сервер із TTL, власним TCP-протоколом та бінарним Write-Ahead Log (`SET` / `DEL` / `CLEAR`) для відновлення після збою. |
| **[lumi](https://github.com/txltedxgod/lumi)** | Фронтенд · Vanilla JS | Трекер звичок і цілей без зовнішніх залежностей на чистому HTML, CSS та ES6-модулях із `localStorage`, SVG-індикаторами та світлою/темною темами. |

## Чим відрізняються проєкти

- **Системи та сховища (`turbokv`, `zenith-gateway`)** — фокус на контролі пам'яті, примітивах конкурентності та роботі на рівні мережевих протоколів у C++17 і Rust.
- **Прикладний AI (`docassist`, `rag-fusion-engine`)** — фокус на нарізці документів, гібридному ранжуванні та стрімінгу відповідей через FastAPI й `pgvector`.
- **Інтерактивні застосунки (`DotaCoach`, `syncspace-crdt`, `lumi`)** — фокус на чуйному інтерфейсі, синхронізації локального стану та зручній візуальній ергономіці.

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/github-contribution-grid-snake.svg" />
    <img alt="Графік активності контрибуцій" src="assets/github-contribution-grid-snake.svg" width="100%" />
  </picture>
</div>

<p align="center">
  <sub>txltedxgod. · <a href="https://prosefy.me/">prosefy.me</a></sub>
</p>
