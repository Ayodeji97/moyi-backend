# Moyi Backend

> The backend for **Moyi**, a private daily gratitude journal for two people. Kotlin, Spring Boot, a modular monolith with 60+ written architecture decisions.

![Kotlin](https://img.shields.io/badge/Kotlin-2.4-7F52FF) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4-6DB33F) ![JDK](https://img.shields.io/badge/JDK-25-orange) ![License](https://img.shields.io/badge/license-MIT-blue)

*Moyi* comes from "Momoyi", Yoruba for "I know your worth." Each day, two people write one thing they're grateful for about the other. Neither can read the other's entry until both have written; then both are revealed together and a shared streak grows.

Clients: [moyi-app](https://github.com/Ayodeji97/moyi-app) (Android + iOS) · [moyi-web](https://github.com/Ayodeji97/moyi-web) (website)

## Highlights

- **Modular monolith:** 11 modules (identity, bond, gratitude, scheduling, notification, media, ai, …), with boundaries enforced by architecture tests.
- **Self-built auth:** Argon2 passwords, RS256 JWTs, refresh rotation with reuse detection, rate limiting, breach-password checks.
- **Semantic search (AI module):** pgvector embeddings behind one provider port (OpenAI / Voyage), hybrid ranking with RRF, and per-couple consent that deletes vectors when withdrawn ([ADR-0054](adr/0054-semantic-search-and-the-ai-module.md)).
- **Reliability:** transactional outbox, push notifications with quiet hours, nightly encrypted backups with a restore drill.
- **Security in CI:** CodeQL, gitleaks, dependency checks, OpenAPI contract diffs on every PR.
- **Every decision written down:** see [`adr/`](adr/).

## Tech stack

Kotlin · Spring Boot · PostgreSQL + pgvector · Valkey (Redis) · Spring AI · Testcontainers · Docker · Kamal · Cloudflare R2 · GitHub Actions

## Run locally

Requires JDK 25 and Docker.

```bash
docker compose up -d                              # Postgres + Valkey
SPRING_PROFILES_ACTIVE=local ./gradlew bootRun    # API on :8080
curl localhost:8080/healthz
```

The `local` profile generates its own signing keys and prints emails to the log, so no secrets are needed. Production configuration, smoke tests and deployment: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Test

```bash
./gradlew build      # unit, integration (Testcontainers) and architecture tests, ktlint, detekt
scripts/smoke.sh     # drives every endpoint against a real Postgres
```

## License

[MIT](LICENSE) © Daniel Ogunleye
