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

Я **txltedxgod**. Створюю інструменти для людей і системи, на яких вони працюють — від спільних вебзастосунків та оверлеїв для Windows до пошукових рушіїв, сховищ даних і API-шлюзів.

Мені цікаво працювати по обидва боки екрана. Візьмімо спільну дошку: для мене важливо, як рухається нотатка під курсором, коли її перетягуєш, і що відбувається під капотом, коли двоє людей одночасно змінюють один об’єкт. Саме цей інтерес поєднує мої проєкти на Python, Rust, C++, TypeScript та C#.

## Вибрані проєкти

### [DotaCoach](https://github.com/txltedxgod/DotaCoach)
Легкий компаньйон для Windows і WPF-оверлей для Dota 2. Отримує стан матчу через локальний HTTP-протокол Game State Integration (GSI) від Valve, підказує ситуативні предмети й будує розбір матчу без читання пам’яті гри.

### [SyncSpace](https://github.com/txltedxgod/syncspace-crdt)
Нескінченне полотно для спільної роботи в реальному часі на TypeScript. Одночасні правки детерміновано зводяться через LWW-Element-Set CRDT із логічним годинником Лампорта та просторовим індексом QuadTree для швидкого рендерингу.

### [Lumi](https://github.com/txltedxgod/lumi)
Персональний трекер звичок і цілей без жодних зовнішніх runtime-залежностей на чистому HTML, CSS та ES6-модулях. Зберігає серії, теплову карту та SVG-кільця прогресу локально в `localStorage` зі світлою й темною темами.

### [DocAssist](https://github.com/txltedxgod/docassist)
Асинхронний RAG-асистент для роботи з документами на FastAPI, SQLAlchemy 2.0 та PostgreSQL `pgvector`. Підтримує фонову індексацію фрагментів, SSE-стрімінг відповідей із посиланнями на джерела та Telegram-бота на `aiogram`.

### [Zenith Gateway](https://github.com/txltedxgod/zenith-gateway)
Асинхронний HTTP API-шлюз і WAF на Rust із використанням Tokio та Axum. Реалізує lock-free обмеження частоти запитів через атомарні token bucket (compare-and-swap) і перевірку політик JWT RBAC.

### [RAG Fusion Engine](https://github.com/txltedxgod/rag-fusion-engine)
Гібридний пошуковий пайплайн на Python, що поєднує векторний пошук і лексичний Okapi BM25+ через Reciprocal Rank Fusion (`1 / (k + rank)`), розширення запитів і переранжування cross-encoder.

### [TurboKV](https://github.com/txltedxgod/turbokv)
In-memory сховище ключів і значень на C++17 із підтримкою TTL, власним TCP-протоколом та бінарним Write-Ahead Log (`SET` / `DEL` / `CLEAR`), який відтворюється під час запуску для відновлення після збою.

---

<p align="center">
  <sub>txltedxgod. · <a href="https://prosefy.me/">prosefy.me</a></sub>
</p>
