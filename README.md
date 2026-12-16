# Hey there, I'm Amandeep Singh! 👋

**Backend Engineer | Java · Spring Boot · PostgreSQL/PostGIS · Redis · RabbitMQ**

I build backend services that are tested, containerized, and deployable — with a focus on relational data modeling, geospatial queries, and reliable async messaging. Currently building **Baskt**, a hyperlocal grocery discovery platform, as a hiring portfolio for junior backend roles.

---

## 🛠️ Skills

**Backend**
- **Languages**: ![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat&logo=openjdk&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
- **Frameworks**: Spring Boot 4, Spring Security (JWT / OAuth2 resource server), Spring Data JPA, Spring AMQP, Spring Mail, Spring Scheduling
- **Data**: PostgreSQL 16, **PostGIS** (geospatial), `pg_trgm` (fuzzy text search), Flyway migrations, `JdbcTemplate` for SQL-first access, optimistic locking with version columns
- **Infrastructure**: Redis (caching + rate limiting with Bucket4j), RabbitMQ (publish-after-commit, retry, dead-letter queue), MinIO/S3 (presigned uploads), Docker + Docker Compose
- **Testing**: JUnit 5, Mockito, MockMvc, **Testcontainers** (PostGIS, Redis, RabbitMQ), GreenMail
- **CI/CD**: GitHub Actions — build + full test suite on every push, PR-gated merges

**Cloud / Data (background)**
- Azure Data Factory, Synapse Analytics, Azure Data Lake, Databricks, PySpark — from earlier data-engineering work

## 🎓 Certifications
- Microsoft Certified: **Azure Data Engineer Associate (DP-203)**
- Microsoft Certified: **Azure Data Fundamentals (DP-900)**

## 🚀 Projects

### Baskt — hyperlocal grocery discovery platform (Java / Spring Boot)
![CI](https://github.com/amandeepnitj/Baskt/actions/workflows/ci.yml/badge.svg)
A discovery-only platform where stores list items and prices, customers search the nearest stores, and WhatsApp click-to-chat connects them.

- **Geospatial search in one SQL query** — `ST_DWithin` (GiST-indexed radius filter) + `pg_trgm` fuzzy name match + distance sort, with a typo-tolerant `ILIKE` fallback
- **Per-store inventory with optimistic locking** — composite key, `version` column, `409 Conflict` on stale writes, `ON CONFLICT DO NOTHING` for race-safe first inserts
- **CSV bulk upload** — all-or-nothing validation, `batchUpdate` upserts, per-row error report persisted to `upload_jobs`
- **Inquiries over RabbitMQ** — publish-after-commit via `@TransactionalEventListener`, idempotent consumer (`status == NOTIFIED` skip), 3-attempt retry with backoff → dead-letter queue
- **Redis caching + rate limiting** — `@Cacheable` on search with rounded-coordinate keys (60 s TTL) and Bucket4j token buckets (10 logins/min per IP, 30 searches/min per user)
- **Security** — stateless JWT via OAuth2 resource server, method-level `@PreAuthorize`, role + ownership checks, consistent `{"error": "..."}` responses across 400/401/403/404/409/500
- **Presigned S3/MinIO uploads** — two-step image flow (sign → client PUT → attach key)
- **Tests** — Testcontainers-backed integration suite covering every endpoint, plus Mockito unit tests, all gated by CI

[View the repo](https://github.com/amandeepnitj/Baskt)

### Real-Time Weather Streaming and Forecasting Dashboard (Azure)
🌦️ Streaming pipeline + forecasting dashboard. [Link](https://github.com/amandeepnitj/Azure-Weather-Streaming)

### End-to-End Data Pipeline for Analytics (Azure)
📊 ETL pipeline with ADF + Synapse. [Link](https://github.com/amandeepnitj/Sales-Sync-Analytics)

## 🌟 What I'm Working On
- Finishing Baskt's **React frontend** (login, search + map, store detail, owner inventory)
- Deploying Baskt to a cloud host with a managed PostGIS database
- Writing up the design decisions: optimistic locking, publish-after-commit, cache-key rounding

## 📬 Let's Connect
- [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amandeep-singh-a6940a123/)
- **Email**: amandeepsingh.mann13@gmail.com

*"Build it, test it, ship it — then explain why it works."* 🚀
