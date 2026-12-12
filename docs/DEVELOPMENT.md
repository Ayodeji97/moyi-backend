# Development guide

Full setup, architecture and operations notes. The project overview is in the [README](../README.md).


## What is this

The backend for **Moyi** — "Momoyi" in Yoruba, "I know your worth." A
private space for two people, often apart, to each write one thing
they're grateful for about the other, every day. Neither can read the
other's entry until both have written theirs — then both are revealed
together, and a streak tracks the days you both showed up.

One Kotlin/Spring Boot service. Built as a learning project alongside
Philipp Lackner's *Building Industry-Level Kotlin Backends With Spring
Boot* course, deliberately diverging from the course's chat-app shape
wherever this domain — scheduled, timezone-dependent, two-person-private —
actually differs from request/response chat. Every divergence is recorded
as an ADR in [`adr/`](../adr).

## Why it exists

Two reasons, both real: to actually ship a small, correctly-built product
for two people who are far apart, and to learn backend engineering deeply
enough to defend every decision in an interview — not just follow a
tutorial. See `adr/` for the record of what was decided and why, and
`docs/learning-log.md` for the record of what was actually learned
building it.

## How do I run it

**Prerequisites**
- JDK 25 (e.g. via [SDKMAN](https://sdkman.io): `sdk install java 25.0.4-tem`)
- Docker. Colima (`brew install colima docker docker-compose`, then
  `colima start`) works and is what this project is developed against;
  Docker Desktop works too.
  - **Colima only**: Testcontainers (used by the integration tests) needs
    to know where Colima's Docker socket is. Add this to
    `~/.testcontainers.properties` (create it if it doesn't exist),
    replacing the path with your own username:
    ```
    docker.host=unix:///Users/<you>/.colima/default/docker.sock
    ```
    (The other half of this — telling Testcontainers' Ryuk reaper the
    socket path *inside* the Docker host — is already handled in
    `build-logic`'s test configuration and needs no per-developer setup.)

**Running it**
```
docker compose up -d          # Postgres 18 + Redis (Valkey) for local dev
./gradlew bootRun             # starts the app on :8080, profile: default
curl localhost:8080/healthz                 # the health the proxy routes on
curl localhost:8081/actuator/prometheus     # metrics, on the management port
```
Search needs the `unaccent` extension, which the official image ships (V25 creates it,
and `btree_gin`, which the image ships too: ADR-0039).
For the app to actually reach the Postgres/Redis started above, run it
with the `local` profile instead: `SPRING_PROFILES_ACTIVE=local ./gradlew bootRun`.
The `local` profile also writes outgoing email to the log instead of
sending it, so a verification link is read from the console. Every other
profile defaults to Resend and refuses to start without
`MOYI_NOTIFICATION_EMAIL_RESEND_API_KEY` and `MOYI_NOTIFICATION_EMAIL_FROM`
— by design, so a mute production is a failed deploy rather than a quiet one.
The same posture applies to the access-token signing key: `local` generates
an ephemeral RSA pair at startup (tokens die with the process, and the log
says so at WARN); every other profile needs
`MOYI_SECURITY_JWT_PRIVATE_KEY_PEM` and `MOYI_SECURITY_JWT_PUBLIC_KEY_PEM`,
generated with the two `openssl` lines in ADR-0019. Likewise the three
link bases a verification, reset or invite link is built on:
`MOYI_IDENTITY_VERIFICATION_LINK_BASE_URL`,
`MOYI_IDENTITY_VERIFICATION_RESET_LINK_BASE_URL` and
`MOYI_BOND_INVITE_LINK_BASE_URL`, pages on the marketing site (`getmoyi.app`,
built from the separate `moyi-web` repository since 2026-11-16); `local`
points them at `localhost:3000`, and nothing else has a default, because a
token travels in the link (ADR-0018's amendment). Set all three together: a boot
reports only the first one missing. So are the current legal documents
(ADR-0056): `MOYI_LEGAL_{TERMS,PRIVACY,SUMMARY}_{VERSION,URL}`, the version
every consent row records and the page it is read at. Everything under
`/api/v1` except the auth endpoints and `GET /meta/legal` needs `Authorization: Bearer <token>`;
`GET /api/v1/me` is the endpoint to try it on.

Since slice F (ADR-0023) the compose Redis (Valkey) matters too: it holds
the rate-limit buckets of doc 06 §4. The app boots without it — a Redis
that does not answer makes the limiter fail *open*, with a WARN in the
log and the `moyi.rate_limit.backend_unavailable` counter going up, never
a refused login. Two more environment values are needed outside `local`:
`MOYI_SECURITY_HASHING_SECRET` (at least 32 characters; `openssl rand
-base64 48` makes one), the HMAC key behind `consent_records.ip_hash` and
the Redis keys, which `local` again generates per process; and
`MOYI_SECURITY_CLIENT_ADDRESS_TRUSTED_PROXIES` (comma-separated CIDRs, or
`…_PROXIES_0`, `…_PROXIES_1` one per entry), the proxies whose
`X-Forwarded-For` is believed, and
`MOYI_SECURITY_CLIENT_ADDRESS_TRUSTED_PROXY_HOSTS`, the same by name,
resolved every few seconds to the name's current addresses (production
sets `kamal-proxy` there and no range: ADR-0062). Both left empty, no header is believed and the
socket address is the client — which behind kamal-proxy means every
request shares one per-IP bucket, over-strict and visible rather than
forgeable and silent. `local` trusts loopback so `curl -H
'X-Forwarded-For: …'` can pick an address, which is how the smoke script
drives the per-IP limits.

`./gradlew build` runs the full local verification loop: compile, ktlint,
detekt, and tests — including integration tests that spin up a real
Postgres via Testcontainers (needs Docker running).

### Using it by hand

There is no app yet, so the daily loop is run from a terminal or from Bruno:

```
scripts/moyi login you@example.com        # once; MOYI_PROFILE=<name> for a second person
scripts/moyi bond new "Us" Africa/Lagos   # prints the code to send your partner
scripts/moyi write "Thank you for the tea."
scripts/moyi today
scripts/moyi streak
scripts/moyi search "the long walk"       # the days whose entries hold those words
scripts/moyi on-this-day
scripts/moyi milestones                   # 7, 30, 100 and 365 days you both wrote: which, and when
```

`scripts/moyi help` lists the rest. It talks to `MOYI_API` (this machine by default), and
refuses plain `http` to any other host: your password travels there. `tools/bruno` is the
same requests as a [Bruno](https://www.usebruno.com) collection. Both only send requests:
every rule is the server's.

## How do I test it

Three layers, cheapest first.

1. **`./gradlew build`** — every unit, integration and architecture test,
   against a Testcontainers Postgres. Green here is a claim about *this*
   machine (see `docs/learning-log.md`, 2026-09-19 onward).
2. **`scripts/smoke.sh`** — boots the packaged jar with the `local` profile
   against the compose Postgres and drives every endpoint that exists with
   `curl`, on the happy path and on the edges that have bitten before:
   malformed JSON, wrong method, a reused token, an unknown address, a
   duplicate registration. It reads the verification link out of the log,
   because the `local` profile writes email there instead of sending it, and
   it checks the rows afterwards. It also drives every rate limit in doc
   06 §4 to its 429 — headers, `Retry-After` and copy — and flushes the
   compose Valkey between sections so the buckets do not decide what the
   next probe sees. `--no-build` reuses the jar; `PORT=18080`
   boots elsewhere; `--attach` probes a server you started yourself (set
   `MOYI_LOG` to its log file). Exit status is the number of failures. The
   last line counts the passed, the failed and the skipped: a check the run
   could not make (no `psql`, or a timing it needs did not happen) is a skip,
   not a pass.
3. **By hand.** Start the app (`SPRING_PROFILES_ACTIVE=local ./gradlew
   bootRun`), then `curl` the endpoints in `06` — the script is the worked
   example of every request body and every expected status. Rows are one
   `docker compose exec postgres psql -U moyi -d moyi` away.

What the smoke script deliberately does not do: replace the tests. It runs
after them, on the artifact that ships, because three of Phase 1's real
defects were found only that way.

**The API contract.** `contracts/openapi.json` is the OpenAPI document the
client is generated from (doc 06 §5, ADR-0024). It is generated by springdoc
from the running application and committed; `OpenApiContractTest` in `app`
validates it and fails when the committed file is stale — the message tells
you the one `cp` to run, and the diff you then see in the PR *is* the API
changing. Locally the live document is at `/v3/api-docs` under the `local`
profile, behind a bearer like everything else; production serves none. On a
pull request, `.github/workflows/api-contract.yml` diffs the file against
`main` with oasdiff and fails on a breaking change unless the PR carries the
`breaking-api-change` label; on merge it attaches the file to the rolling
`api-latest` release.

The document's base URL is the host (`https://api.getmoyi.app`, or
`http://localhost:8080` locally) and every path carries `/api/v1`. Every
status an operation can answer is declared on it, every field of a success
body is `required` (a nullable one says `null` in its type), and every error
body carries `traceId`, the id the server's log lines for that request carry
(ADR-0024, amended 2026-11-08).

## How is it structured

A **modular monolith** (ADR-0001): one deployable Spring Boot service,
internally decomposed into Gradle modules with boundaries that are
enforced by tests rather than by good intentions. Microservices would buy
scaling headroom a two-people-per-Bond product will not need for years,
at the cost of distributed transactions and multiplied ops. A ball-of-mud
monolith would teach nothing. This is the middle.

What the API does in each state (every action, where it leads, and every refusal with
its reason), and every answer each endpoint can give, is laid out in
[`docs/state-map/`](./state-map/README.md): three machine pages, an endpoints page and
five journeys, generated from data that CI checks against the contract and the error codes.

```
moyi-backend/
├─ build-logic/     convention plugins shared across modules
├─ app/             @SpringBootApplication, wiring — depends on everything
├─ common/          core, web, security, events, testing — shared, no domain logic
├─ modules/         identity, bond, gratitude, media, notification,
│                   scheduling, admin, analytics, ai, support, export — the actual domain
├─ contracts/       OpenAPI generation for the client
├─ config/          detekt configuration (only the tuned rules)
├─ adr/             architecture decision records
├─ revision/        course-concept notes (what the course taught vs.
│                   what this project does, and why)
└─ docs/            learning log, course workflow, other documentation
```

### How the modules relate

`app` exists only to wire things together. Every domain module may use
`common`, and modules talk to each other **only through another module's
`api` package** — never by reaching into its internals.

```mermaid
flowchart TD
    app["<b>app</b> — @SpringBootApplication, wiring only"]

    identity["identity"]
    bond["bond"]
    gratitude["gratitude"]
    media["media"]
    notification["notification"]
    scheduling["scheduling"]
    admin["admin — console under /admin: sign-in, MFA, audit log (ADR-0055)"]
    analytics["analytics"]
    support["support"]
    export["export"]

    common["<b>common</b> — core · web · security · events · testing"]

    app --> identity & bond & gratitude & media
    app --> notification & scheduling & admin & analytics & support & export

    identity & bond & gratitude & media --> common
    notification & scheduling & admin & analytics & support & export --> common

    gratitude -. "only via bond's api" .-> bond
    gratitude -. "only via identity's api" .-> identity
    scheduling -. "only via gratitude's api" .-> gratitude
    support -. "only via identity's api" .-> identity
    scheduling -. "only via identity's api" .-> identity
    export -. "only via each one's api" .-> gratitude & bond & identity & media & support
    scheduling -. "only via export's api" .-> export

    classDef wiring fill:#f4cccc,stroke:#a61c00,stroke-width:2px,color:#1a1a1a
    classDef shared fill:#cfe2f3,stroke:#1155cc,stroke-width:2px,color:#1a1a1a
    class app wiring
    class common shared
```

Those dotted arrows are the ones that matter. The reveal gate needs
`gratitude` to ask `bond` "is this person really a member here?"
synchronously, mid-request, and, since C6a, `identity` "which language
does this member read?", for the day's prompt; and `scheduling`'s close job has to ask
`gratitude` to settle the days that have ended — so unlike the course
(whose modules never
call each other and communicate over RabbitMQ), we do have direct
cross-module calls. They are confined to `api` packages, and everything
else is Kotlin `internal`, so the compiler makes the alternative
impossible rather than merely discouraged.

One call cannot be made that way. Ending a bond is `bond`'s and the
entries are `gratitude`'s, and `gratitude` already depends on `bond`, so
a call back would be a cycle. `bond` records the fact and publishes an
event in the same transaction; `common/events` holds it in a
transactional outbox, and `scheduling`'s outbox poller hands it to
`gratitude`'s consumer every two seconds (ADR-0035). Account deletion is the
same shape turned the other way: `identity` carries it out and publishes
`AccountDeleted`, and `bond`, `gratitude`, `media` and `support`, which all
know of `identity` and not it of them, each erase their own share from the
event (ADR-0058); `export` is told the same way, and deletes the person's
archives. The data export (ADR-0059) is the one module that reads from five
others, each through its `api`, and each of them decides what of its own a
person may have; nothing depends on `export` but `scheduling`, which builds
the archives on a timer.

### Layers inside a single module

Every module in `modules/` is organised the same way. Dependencies point
**inwards**: `domain` sits at the centre and depends on nothing, which is
what lets business rules be tested without Spring, a database or HTTP.

```mermaid
flowchart TD
    client(["HTTP client"])
    sibling(["another module"])
    db[("PostgreSQL")]

    subgraph module ["modules/identity — one module"]
        direction TB
        api["<b>api</b> — public<br/>interfaces + DTOs<br/><i>the only way in from other modules</i>"]
        web["<b>web</b> — internal<br/>controllers, request/response DTOs, mappers"]
        service["<b>service</b> — internal<br/>orchestration, transaction boundaries"]
        infra["<b>infra</b> — internal<br/>JPA entities, repositories, vendor SDKs"]
        domain["<b>domain</b> — internal<br/>models + business rules<br/><i>depends on nothing</i>"]

        web --> service
        web --> domain
        service --> infra
        service --> domain
        service -. implements .-> api
        infra --> domain
    end

    client --> web
    sibling --> api
    infra --> db

    classDef innermost fill:#d9ead3,stroke:#38761d,stroke-width:2px,color:#1a1a1a
    classDef contract fill:#fff2cc,stroke:#bf9000,stroke-width:2px,color:#1a1a1a
    class domain innermost
    class api contract
```

| Layer | Visibility | Holds | May depend on |
|---|---|---|---|
| `api` | **public** | Interfaces and DTOs other modules call | nothing |
| `web` | `internal` | Controllers, HTTP DTOs, mappers | `service`, `domain` |
| `service` | `internal` | Orchestration, transactions | `domain`, `infra`, `api` |
| `infra` | `internal` | JPA entities, repositories, SDKs | `domain`, and `api` when it is the adapter behind a port that has nothing to orchestrate (the Resend client behind `EmailSender`) |
| `domain` | `internal` | Models, business rules | nothing |

```
modules/<name>/src/main/kotlin/com/moyi/<name>/
├─ api/                        PUBLIC — the inter-module contract
│  ├─ <Name>Api.kt
│  └─ dto/
├─ web/                        internal — the HTTP edge
│  ├─ controllers/
│  ├─ dto/
│  └─ mappers/
├─ service/                    internal — orchestration
├─ domain/                     internal — innermost
│  ├─ model/
│  └─ exception/
└─ infra/                      internal — technology details
   └─ database/
      ├─ entities/             JPA @Entity, kept out of domain
      ├─ mappers/              entity ↔ domain model
      └─ repositories/
```

Note that JPA entities live in `infra`, **separate from the domain
model**, with mappers between them. It costs a mapping layer and buys a
domain model that owes nothing to Hibernate.

> **A naming note if you are following the course.** Philipp uses `api/`
> for the HTTP layer, because his modules never call each other so the
> name is free. Ours is reserved for the inter-module contract (doc 05
> §2.1), so his `api/` is our `web/`. His modules also share one package
> root across all of them; ours are namespaced `com.moyi.<module>`, which
> avoids split packages and is what makes the rules below expressible.

### Where the schema lives

A module owns the migrations for the tables it owns
(**ADR-0014**): they sit in `modules/<name>/src/main/resources/db/migration`,
and Flyway merges every `classpath:db/migration` it finds, so `app` picks
them up through the dependency it already has. `app` keeps only what
belongs to no module — currently the `CREATE EXTENSION` statements.

This is not tidiness. A module's entities and repositories are
`internal`, so `app` physically cannot name them, so the tests that prove
the mapping matches the schema have to run *inside* the module — and a
test inside the module needs the migration on its own classpath.

Version numbers are **one global sequence** across all modules, because
there is one schema. Take the next free number. Two branches that claim
the same one collide loudly: Flyway refuses to start.

### The rules are executable

None of the above is guidance. It is enforced in CI by
[`ArchitectureTest.kt`](app/src/test/kotlin/com/moyi/app/ArchitectureTest.kt),
which fails the build on: a layer depending outwards, an `@Entity`
outside `infra`, a controller outside `web`, a public declaration of any
kind outside `api`, `java.util.Date`, or field injection. One further
rule holds the rest up: every file under `modules/` must declare a
`com.moyi.<module>.<layer>` package, because that convention is what all
the others resolve against — a file that breaks it is not rejected by
them, it is invisible to them.

Each rule was verified by writing a real violation and watching it fail,
running the build the ordinary way with no flags — a rule that has never
failed is not yet known to work, and one that never runs cannot fail.

## How is it reviewed

Solo project, so review is automated rather than delegated (doc 18 §11):

- Every change goes through a PR — never a direct push to `main`, which
  is branch-protected and requires the `quality` and `gitleaks` checks.
- The PR template carries a ten-question hostile-reviewer checklist,
  filled in per PR rather than ticked through.
- `.github/workflows/claude-code-review.yml` posts an automated review on
  each non-draft PR when it is opened, reopened, or marked ready. It
  reviews the diff against the Kotlin/Spring conventions, architecture,
  testing strategy, and ADRs. It deliberately does not run on every push:
  the review plugin declines a PR it has already reviewed, so a per-push
  trigger would add no-op runs rather than fresher reviews. Re-run the
  workflow from the Actions tab to review again after pushing fixes.

**One-time setup to activate the automated review.** Both steps are
required — the token alone is not enough. Do only step 2 and every PR
fails with `401 Unauthorized - Claude Code is not installed on this
repository`.

**1. Install the Claude GitHub App** on this repository:
<https://github.com/apps/claude>. This is what grants the workflow
permission to act on the repo; without it the action fails with *"Claude
Code is not installed on this repository."*

**2. Create the auth token and store it as a repository secret:**

```
claude setup-token
gh secret set CLAUDE_CODE_OAUTH_TOKEN --repo Ayodeji97/moyi-backend
```

(Or paste it under Settings → Secrets and variables → Actions → New
repository secret, named `CLAUDE_CODE_OAUTH_TOKEN`.)

Using the OAuth token rather than an `ANTHROPIC_API_KEY` bills against
the Claude subscription instead of separate API credits.

Until the secret exists the job skips with a notice rather than failing.
Once it exists but the app is not installed, the job **fails** — that is
deliberate, because a review that cannot run should be visible rather
than quietly green.

**When the `review` check cannot be trusted.** There is one case that is
neither of the above: `claude-code-action` refuses to run whenever
`claude-code-review.yml` differs from the copy on `main`, and it reports
that refusal as *success*. Any PR that edits the review workflow
therefore gets a green `review` check having reviewed nothing. The job
emits a warning in its summary when it detects this, but the check still
passes — so a workflow change is reviewed by hand, and only proven by
merging it and watching the PR after it.

Note the review posts a single summary comment and a check run; GitHub
has no mechanism to show it as a *requested reviewer*.

## How do I deploy it

With [Kamal 2](https://kamal-deploy.org), from a Mac, to one Hetzner server
(`config/deploy.yml`). CI (`.github/workflows/ci.yml`) builds, tests and, on
every merge to `main`, publishes the image to GHCR, built from
`app/Dockerfile` (Ubuntu 24.04, Temurin's JRE 25, libvips and ffmpeg;
ADR-0052). One tag (the commit's SHA, and `latest`) serves linux/arm64,
for the Hetzner CAX server, and linux/amd64, each built natively on its own
runner. A deploy never builds: it names a commit on `main` that CI has
already published. The one image runs as two Kamal roles: `web`, the API
behind kamal-proxy, and `media-worker`, which decodes uploaded photos and
voice notes and has no port (`ops/media-worker/README.md`).

To build the image locally (the context is the directory holding the jar):

```
./gradlew :app:bootJar
docker build -f app/Dockerfile -t moyi:local app/build/libs
```

```
git switch main && git pull --ff-only
kamal deploy --skip-push --version=$(git rev-parse HEAD)
```

Pull, not just fetch. Kamal pulls the image for `--version`, but it reads
`config/deploy.yml` from the working tree: deploying `origin/main` from a
local `main` that is behind boots the new image with the old config (the
incident of 2026-10-28, `docs/learning-log.md`). The `pre-deploy` hook
(`.kamal/hooks/pre-deploy`) enforces this: it refuses the deploy unless
`HEAD` is the version being deployed, no tracked file is modified, and
`HEAD` is `origin/main` after a fresh fetch. Any git failure refuses too. It
runs before `kamal setup`, `redeploy` and `rollback` as well; a rollback
names an older commit by design, so for it only the first check is skipped.
`--skip-hooks` bypasses it, for an emergency only.

`--version` is not optional in practice: without it Kamal uses the local
HEAD, plus an `_uncommitted_…` suffix if anything in the working tree has
changed, and no such tag exists in GHCR. The commit's CI run must have
finished (the `manifest` job writes the tag), and images built before the
`service` label was added to the build are refused by Kamal. The first deploy is `kamal setup`
with the same two flags: it installs Docker on the server, starts Postgres
and Valkey (the accessories, which publish no port), starts kamal-proxy,
which takes a Let's Encrypt certificate for `api.getmoyi.app`, and then
deploys. It does not wait for Postgres to finish initialising before the app
first connects; if the very first boot loses that race, running the same
command again is safe (accessories already running are skipped). Every deploy after that starts the new container beside the old
one and switches traffic only once `/healthz` answers UP.

What it needs on the Mac:

- Kamal 2.12 or later (`gem install kamal`, on a Ruby newer than macOS's).
- The Bitwarden CLI, logged in to the EU server, and
  `BITWARDEN_ACCOUNT` set to the vault's email address. `.kamal/secrets`
  holds references only: each value is read from the secure note
  `moyi-prod` at deploy time, and Kamal asks for the master password once
  per command.
- SSH access as root with `~/.ssh/moyi_hetzner`.

Useful afterwards: `kamal app logs -f` (`--roles=media-worker` for the
worker), `kamal app details`,
`kamal accessory logs postgres`, and `kamal rollback <version>`, which
returns to a previous image in seconds. Migrations are not rolled back, so
every migration stays backward-compatible with the release before it
(doc 10 §4).

**Rolling back past #116**, the first release with the `media-worker` role,
is `kamal rollback <sha> --roles=web`. Kamal 2.12 refuses a rollback unless a
container of that version exists for every role it is asked about
(`container_available?`, which iterates the `--roles` it was given), and no
`media-worker` container exists for an older version. With `--roles=web` only
the API goes back; the worker stays on the newer image (ADR-0052). The
`pre-deploy` hook runs for it as for any rollback.

**A rollback changes the image, never the configuration.** Kamal 2.12's
`rollback` boots the older image with a fresh `docker run` whose environment
comes from this checkout's `config/deploy.yml` and `.kamal/secrets`
(`Cli::Main#rollback` → `Cli::App::Boot#start_new_version` →
`Commands::App#run`), and the `pre-deploy` hook holds this checkout to
`origin/main`. So rolling back past the media switch-on does **not** switch
storage off: the older image starts with R2 configured. Switching storage off
is a pull request, ready-made on the branch `ops/media-storage-off`
(`ops/media-worker/README.md`, "To switch off again").

One accepted exception (ADR-0037, its amendment of 2026-10-28): once anyone
has reacted `ME_TOO`, an image older than V27 answers `500` on every read
that carries that reaction, so `kamal rollback` alone does not recover.
Before rolling back past V27, run one of these against the production
database, then roll back:

- `DELETE FROM reactions WHERE type = 'ME_TOO';` — the reaction is lost.
  **Recommended.**
- `UPDATE reactions SET type = 'HEART' WHERE type = 'ME_TOO';` (or another
  of the four) — the reaction stays, but misstated.

Which of the two is the owner's to rule (ADR-0037 question 13).
