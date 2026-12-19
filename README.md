<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="Hamza EL KHATIB — Backend engineer with 5 years of production Java in Lisbon. BNP Paribas, Inditex, and creator of HELK." width="100%">
</picture>

## Building

<a href="https://hamzaelkhatib.com"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/helk-dark.svg">
  <img src="assets/helk-light.svg" alt="HELK Platform — A self-hosted personal OS with 14 apps behind one account, built on Java 25, Spring Boot 4, Postgres with pgvector, React, Android, and a Rust/Tauri desktop companion." width="100%">
</picture></a>

<br>

<a href="https://github.com/Hamza-EL-KHATIB/pdf-generator"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/pdf-generator-dark.svg"><img src="assets/pdf-generator-light.svg" alt="pdf-generator — Splits long pages into chunks, renders them with Playwright, and merges them with PDFBox into one PDF. Open the repository." width="100%"></picture></a>

## Projects

- **[HELK Platform](https://hamzaelkhatib.com)** — my own self-hosted personal platform, designed, built and run alone: 14 apps behind one account (calendar, money, food, training, health, files, weather, …) plus the public portfolio. Java 25, Spring Boot 4, PostgreSQL + pgvector, React 19 + Vite, Android (Expo/Kotlin), a Rust/Tauri desktop companion, Docker, Caddy on a Hetzner server, Cloudflare R2 (S3 API), Prometheus/Grafana and nightly encrypted backups. Source is private; the site is the public face.
- **[pdf-generator](https://github.com/Hamza-EL-KHATIB/pdf-generator)** — Spring Boot 3 / Java 17 service that splits a page too long for one browser print into chunks, renders them with Playwright in headless Chromium, merges them with PDFBox, and serves the result through an async task API with polling.

## Experience

### BNP Paribas — Legal archiving <sub>via KCS iT · 2025 – present · Lisbon</sub>

- Work on the bank's legal archiving platform in Java 6, 8 and 17 with Spring Boot and Oracle Database; migrate clients from legacy archiving systems to the new platform and onboard new banking clients.
- Re-architected a Spring Boot 3 / Java 17 REST service wrapping a proprietary native library (JNI) for a legacy CAS storage system — replacing a per-request connection pool with a reused singleton, disabling Transparent Huge Pages for the process via a Python script on Linux, and adding bounded async streaming for multi-GB files, retry/failover controls, native handle-leak fixes and unit tests.
- Drive the Jenkins delivery pipeline — automated SonarQube, Fortify and Nexus IQ scans with obsolescence tracking, artifact build and upload to Artifactory, and pre-merge quality gates; introduced Gitflow and commit/push hooks to enforce naming conventions, with scan checks gating merges; now migrating the pipeline to GitLab CI.
- Rebuilt scheduled client document-activity reports (uploads, downloads, users, groups and document types) as native SQL zipped CSV exports, and fixed N+1 query issues in existing reporting jobs.
- Handle production releases and deployments, and provide production support — on-the-spot hotfixes during release windows, failing-query fixes, and triage of services downed by infrastructure upgrades or patching.
- Run internal sessions on agentic coding (setup, configuration and getting started) for colleagues.

### Inditex — Commercial analytics <sub>via NTT DATA · 2022 – 2025 · Remote</sub>

- Built and maintained Java 17 / Spring Boot backend services (REST, GraphQL, MongoDB) powering internal sales, sizing and warehouse stock analytics across retail brands.
- Built the PDF generation service for long product ranking reports (Node.js, Playwright + `pdf-lib`) — managing authenticated headless Chromium contexts, DOM/font readiness detection, zombie process cleanup, Grafana metrics and custom Docker base images.
- Added a caching layer for API responses that change only once a day.
- Was on the production incident rotation; diagnosed and resolved critical production issues.

## How I work

- **Modular backends** — Strong boundaries over premature microservices: dependency-inverted seams, automated architectural gates, and end-to-end ownership from schema to production.
- **Self-hosted operations** — Running real services on my own Linux server behind Caddy TLS, hardened non-root containers, Prometheus/Grafana observability, and nightly encrypted backups with restore drills.
- **AI-assisted engineering** — Using LLMs and coding agents as practical engineering multipliers — from analyzing legacy codebases, refactoring, and test/doc generation to building structured AI features (`pgvector` retrieval, dual OpenAI/Gemini routing) backed by deterministic guardrails (living specs, hooks, and CI import/size/security gates).

## Stack

| Layer | Tools |
| :--- | :--- |
| **Backend** | Java (6 / 8 / 17 / 25), Spring Boot (3 / 4), Spring Security, JPA / Hibernate, REST, GraphQL, Node.js, Maven, JUnit, Mockito |
| **Data & AI** | PostgreSQL + pgvector, Oracle, MongoDB, Redis, OpenAI & Gemini APIs, Playwright, pdf-lib, Apache PDFBox, Cloudflare R2, Azure Blob |
| **Infra & Ops** | Docker, Caddy, Hetzner, Linux, Jenkins, Artifactory, SonarQube, Fortify, Nexus IQ, GitLab CI, GitHub Actions, Prometheus, Grafana, Python |
| **Clients** | React, TypeScript, Vite, Expo / Kotlin (Android), Tauri / Rust (desktop) |

## Education

Bachelor's in Computer Science — Abdelmalek Essaâdi University, Morocco, 2022

## Contact

<a href="https://linkedin.com/in/hamza-el-khatib"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg"><img src="assets/btn-linkedin-light.svg" alt="LinkedIn" width="148"></picture></a>&nbsp;&nbsp;<a href="mailto:contact@hamzaelkhatib.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-email-dark.svg"><img src="assets/btn-email-light.svg" alt="Email me" width="148"></picture></a>

<sub>Arabic (native) · English (C2) · French (B2) · German (A2) · Spanish (A1) · Portuguese (A1)</sub>
