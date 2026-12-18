<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="Hamza EL KHATIB — Backend engineer with 5 years of production Java in Lisbon. BNP Paribas, Inditex, and creator of HELK." width="100%">
</picture>

## Building

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/helk-dark.svg">
  <img src="assets/helk-light.svg" alt="HELK Platform — A self-hosted personal OS with 14 apps behind one account, built on Java 25, Spring Boot 4, Postgres with pgvector, React, Android, and a Rust/Tauri desktop companion." width="100%">
</picture>

<br>

<a href="https://github.com/Hamza-EL-KHATIB/pdf-generator"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/pdf-generator-dark.svg"><img src="assets/pdf-generator-light.svg" alt="pdf-generator — Splits long pages into chunks, renders them with Playwright, and merges them with PDFBox into one PDF. Open the repository." width="100%"></picture></a>

## Experience

### BNP Paribas — Legal archiving <sub>via KCS iT · 2025 – present · Lisbon</sub>

- Lead client migrations from legacy archiving systems onto the newer platform and onboard new banking clients across Java 6, 8, and 17 with Oracle.
- Re-architected a Spring Boot 3 / Java 17 REST service wrapping **Dell EMC Centera** (a legacy CAS storage solution over native JNI) — eliminating native handle leaks, adding bounded async blob streaming for multi-GB files, retry/failover controls, and unit test coverage.
- Built and standardized Jenkins (Kubernetes) → Artifactory → Ansible delivery pipelines with automated SonarQube, Fortify, and Nexus IQ vulnerability and obsolescence gates.
- Reworked scheduled Oracle SQL reporting jobs (replacing failing ORM queries with native SQL zipped CSV exports) and handle releases and Linux server operations.

### Inditex — Commercial analytics <sub>via NTT DATA · 2022 – 2025 · Remote</sub>

- Built and maintained Java 17 / Spring Boot backend services (hexagonal architecture, REST, GraphQL, MongoDB) powering internal sales, sizing, and warehouse stock analytics across retail brands.
- Led development of a Playwright + `pdf-lib` PDF rendering microservice — managing authenticated headless Chromium contexts, DOM/font readiness detection, zombie process cleanup, Grafana metrics, and custom Docker base images.
- Built a JSON-to-Excel reporting pipeline with Apache POI (cached cell styles, dynamic column sizing) backed by Azure Blob Storage.
- Profiled slow warehouse stock breakdown endpoints and batched repeated distribution-center lookups to reduce latency.

## How I work

- **Modular backends** — Strong boundaries over premature microservices: dependency-inverted seams, automated architectural gates, and end-to-end ownership from schema to production.
- **Self-hosted operations** — Running real services on my own Linux server behind Caddy TLS, hardened non-root containers, Prometheus/Grafana observability, and nightly encrypted backups with restore drills.
- **AI-assisted engineering** — Using LLMs and coding agents as practical engineering multipliers — from analyzing legacy codebases, refactoring, and test/doc generation to building structured AI features (`pgvector` retrieval, dual OpenAI/Gemini routing) backed by deterministic guardrails (living specs, hooks, and CI import/size/security gates).

## Stack

| Layer | Tools |
| :--- | :--- |
| **Backend** | Java (6 / 8 / 17 / 25), Spring Boot (3 / 4), Spring Security, JPA / Hibernate, REST, GraphQL, Node.js, Maven, JUnit, Mockito |
| **Data & AI** | PostgreSQL + pgvector, Oracle, MongoDB, Redis, OpenAI & Gemini APIs, Playwright, Apache PDFBox, Apache POI |
| **Infra & Ops** | Docker, Caddy, Linux, Jenkins, GitHub Actions, Ansible, SonarQube, Prometheus, Grafana, Cloudflare R2, Azure Blob |
| **Clients** | React, TypeScript, Vite, Expo / Kotlin (Android), Tauri / Rust (desktop) |

## Contact

<a href="https://linkedin.com/in/hamza-el-khatib"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg"><img src="assets/btn-linkedin-light.svg" alt="LinkedIn" width="148"></picture></a>&nbsp;&nbsp;<a href="mailto:contact@hamzaelkhatib.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-email-dark.svg"><img src="assets/btn-email-light.svg" alt="Email me" width="148"></picture></a>

<sub>Arabic (native) · English (C2) · French (B2) · learning German & Spanish</sub>
