### Alexey Zabaznov — Senior PHP / Laravel Backend Engineer (10+ yrs)

Building reliable, high-load backend systems: **REST APIs, billing & multi-tier affiliate payouts, traffic distribution systems (TDS), payment & postback pipelines, and distributed network tooling**.

I focus on **Day-2 Engineering** — database performance (schema design, indexing, partitioning), idempotency, concurrency safety, observability, and clean production delivery in Docker/Linux. Actively using **AI-augmented engineering workflows** (Claude Code, Antigravity, OpenCode) paired with strict static analysis and automated tests.

---

#### Core Stack & Focus

| Area | Technologies & Practices |
|---|---|
| **Primary Backend (10+ yrs)** | PHP 8.x, Laravel (up to 12), Lumen, Filament 5, Sanctum, REST APIs, S2S Postbacks & Webhooks |
| **Data & High-Load** | PostgreSQL, MySQL (query optimization, `EXPLAIN`, table partitioning), Redis (caching, locks, rate limiting) |
| **Async & Queues** | Laravel Queues / Horizon, RabbitMQ, Transactional Outbox, Idempotency & DLQ |
| **Infrastructure** | Linux (Ubuntu), Docker, Nginx, systemd / supervisor, GitHub Actions CI/CD, Makefile |
| **Auxiliary & Tooling** | Go (proxies, distributed workers, CLI daemons), TypeScript / Vue 3 / React, Chrome & GNOME Extensions |

---

#### Selected Public Projects

> *Note: Most of my 10+ years of FinTech, billing, and multi-tier affiliate backend work lives in private NDA repositories. Below is a selection of public Laravel apps, distributed Go workers, LLM infrastructure, and security tooling.*

| Project | Stack | Highlights |
|---|---|---|
| **[kee-pass](https://github.com/alexlimon404/kee-pass)** | `PHP 8` `Laravel 12` `Filament 5` | Self-hosted credential vault & knowledge base with KeePass import, scoped ownership, and full-text search |
| **[blog](https://github.com/alexlimon404/blog)** | `PHP 8` `Laravel 12` `Filament 5` | SEO-oriented publishing CMS with IndexNow, RSS, Firebase Web Push API, visit analytics, and Telescope |
| **[scanner-external-go](https://github.com/alexlimon404/scanner-external-go)** | `Go` `Laravel` `Shodan` | Distributed Go worker polling a Laravel control server for TCP port scanning & IP enrichment |
| **[ollama-proxy](https://github.com/alexlimon404/ollama-proxy)** | `Go` `SQLite/PG` `LLM` | Transparent logging & load-balancing HTTP proxy for Ollama/LLMs with a web admin panel |
| **[log-awg](https://github.com/alexlimon404/log-awg)** | `Go` `PostgreSQL` `sqlc` | System daemon collecting AmneziaWG VPN peer metrics & snapshots into PostgreSQL with migrations |
| **[ai-chat-go](https://github.com/alexlimon404/ai-chat-go)** | `Go` `PHP` `LLM API` | High-throughput LLM chat backend controller in Go, ported from a production PHP service |
| **[api-proxy](https://github.com/alexlimon404/api-proxy)** | `Go` `HTTP` | Caching HTTP proxy for GET workloads with configurable TTL and runtime metrics |
| **[ip-compass](https://github.com/alexlimon404/ip-compass)** | `Go` `CLI` | Multi-threaded CLI utility for bulk IP/domain/URL geolocation and provider lookup |
| **[Argos](https://github.com/alexlimon404/Argos)** | `JS` `WebExt` | Browser extension for IP/domain/hash/CVE lookup across 50+ Threat Intel & antifraud sources |

---

#### Engineering Principles
- **Correctness under load:** idempotent webhooks & postbacks, double-entry accounting, explicit locks, and automated tests.
- **No magic in production:** reproducible deployments, explicit timeouts/retries/DLQs, and measurable benchmarks over guesswork.
- **AI with guardrails:** AI accelerates scaffolding, refactoring, and test coverage; architecture, security boundaries, and verification stay human-owned.

---

#### Links
- **Resume:** [EN](https://alexlimon404.github.io/resume/?lang=en) · [RU](https://alexlimon404.github.io/resume/)
- **LinkedIn:** [alexey-zabaznov](https://www.linkedin.com/in/alexey-zabaznov-192305105/)
- **Telegram:** [@bitbuynow](https://t.me/bitbuynow)
- **Email:** [thebestprogramm@gmail.com](mailto:thebestprogramm@gmail.com)
