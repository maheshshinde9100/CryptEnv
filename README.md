# CryptEnv

**Secrets management for developers — encrypted, versioned, audited, and injected at runtime.**

CryptEnv is a full-stack secrets platform: a Spring Boot API with envelope encryption and a React dashboard, plus a CLI, a VS Code extension and Node/Java/Python SDKs that fetch and decrypt secrets on demand. Secrets are encrypted with AES-256-GCM, versioned on every change, governed by roles, approvals and JIT grants, and synced to the providers your deployments already use.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![npm cryptenv-cli](https://img.shields.io/badge/npm-cryptenv--cli-CB3837?logo=npm)](https://www.npmjs.com/package/cryptenv-cli)
[![npm cryptenv-sdk](https://img.shields.io/badge/npm-cryptenv--sdk-CB3837?logo=npm)](https://www.npmjs.com/package/cryptenv-sdk)
[![Maven Central](https://img.shields.io/badge/Maven%20Central-io.github.maheshshinde9100-orange?logo=apache-maven)](https://central.sonatype.com/artifact/com.maheshshinde/cryptenv-sdk)
[![VS Code Marketplace](https://img.shields.io/badge/VS%20Code-Marketplace-007ACC?logo=visualstudiocode)](https://marketplace.visualstudio.com/)

![CryptEnv landing page](docs/assets/landing-page.png)

## Live Products

| Product | Description |
| --- | --- |
| **Core API** | Spring Boot 3.2 / Java 17 backend — authentication, encryption, secrets, governance, integrations |
| **Dashboard** | React 18 + Vite + Tailwind management console |
| **CLI** | `cryptenv-cli` — login, secret CRUD, runtime injection, scanning and JIT workflows |
| **VS Code Extension** | Secrets Explorer sidebar + 22 commands |
| **Node SDK** | `cryptenv-sdk` — runtime secret consumption with client-side decryption |
| **Java SDK** | `com.maheshshinde:cryptenv-sdk` — Maven Central |
| **Python SDK** | `cryptenv` — Python 3.9+ |

---

## Table of Contents

- [Why CryptEnv](#why-cryptenv)
- [Feature Inventory](#feature-inventory)
  - [Authentication & Account Security](#1-authentication--account-security)
  - [Workspaces, Projects, Environments & Access Control](#2-workspaces-projects-environments--access-control)
  - [Encryption & Cryptography](#3-encryption--cryptography)
  - [Secret Management & Lifecycle](#4-secret-management--lifecycle)
  - [Governance & Access Requests](#5-governance--access-requests)
  - [Audit & Compliance](#6-audit--compliance)
  - [Automation, Webhooks & Notifications](#7-automation-webhooks--notifications)
  - [Detection, Security Posture & AI Copilot](#8-detection-security-posture--ai-copilot)
  - [Provider Integrations & Sync](#9-provider-integrations--sync)
  - [Clients & Surfaces](#10-clients--surfaces)
- [Architecture](#architecture)
- [Security Model](#security-model)
- [Secret Lifecycle](#secret-lifecycle)
- [Rotation & Approvals](#rotation--approvals)
- [Runtime Injection](#runtime-injection)
- [Quick Start](#quick-start)
- [Environment Variables](#environment-variables)
- [Email Verification, Password Reset & Google Sign-In Troubleshooting](#email-verification-password-reset--google-sign-in-troubleshooting)
- [API Surface](#api-surface)
- [Repository Layout](#repository-layout)
- [Build & Test](#build--test)
- [Deployment](#deployment)
- [Known Limitations](#known-limitations)
- [License](#license)
- [Developer](#developer)

---

## Why CryptEnv

- **Zero-trust secret delivery** — values are encrypted at rest with AES-256-GCM under a workspace key envelope, and decrypted by clients on their own machine with the workspace key.
- **Everything is versioned and audited** — every secret change creates an immutable `SecretVersion` and an `AuditLog` entry; history, diffs and rollback are first-class.
- **Governance built in** — workspace roles, invitations, approvals with TTL, break-glass JIT requests, periodic access reviews, rotation policies and master key rotation.
- **Continuous security checks** — drift detection, leak scanning, security incidents, a posture score and an AI security copilot API.
- **Works where you deploy** — 51 integration providers with a native sync adapter for the major pipelines, plus CLI injection (`cryptenv run`), SDKs and `.env` import/export.
- **Docker-first** — a single `docker compose up` brings up the API, dashboard, PostgreSQL and MailHog.

---

## Feature Inventory

### 1. Authentication & Account Security

| Feature | Details |
| --- | --- |
| Email + password registration | Password policy enforced; Argon2id hashing with transparent BCrypt migration for legacy hashes |
| Email verification | 6-digit codes, stored hashed, 10-minute TTL, 5 attempts; `/api/auth/email-verification/verify`, `/resend`, `/status`; `/verify-email` page in dashboard and CLI |
| Login & sessions | JWT access token (HS256, default 15 min) + rotating refresh token (7 days) with reuse detection |
| Token revocation | Per-token `jti` denylist; logout revokes refresh token and access token; password reset revokes all sessions |
| Password reset | Emailed code → single-use `resetToken` (15 min) → password reset + session revocation |
| Callback-compatible reset links | Backend builds links from `CRYPTENV_DASHBOARD_URL` (`/forgot-password`) |
| Multi-factor authentication (TOTP) | Setup/enable/disable with QR provisioning URI, ±1 step verification window, recovery codes, step-up MFA challenge/verify |
| Account lockout | Locked after 5 failed login attempts |
| API keys | `ce_live_*` keys, shown once, stored SHA-256 hashed, regenerate endpoint |
| Google OAuth 2.0 sign-in | Signed HMAC state, authorize/callback endpoints, dashboard callback route, OAuth connections listing |
| Device-code login | `/request`, `/approve`, `/poll` flow for headless/CLI environments |
| Rate limiting | Token bucket on all routes and a stricter bucket on `/api/auth/*`; proxy-aware trust setting |
| Security headers & CORS | Origin allowlist, 32 KB max request header size, forward-header strategy for proxies |
| Machine foundations | `MachineIdentity`, `WorkloadKey` and `OidcFederatedIdentity` domain models and services (API-only, no dashboard screen yet) |

### 2. Workspaces, Projects, Environments & Access Control

- **Workspaces** — the top-level tenant for secrets, members, integrations and audit.
- **Workspace membership & roles** — `OWNER`, `ADMIN`, `MEMBER`, `VIEWER` style role model with granular `Permission` entities.
- **Invitations** — invite by email, accept/decline, expiry handling.
- **Projects & Environments** — logical grouping of secrets (e.g. `production`, `staging`, `development`) with environment-scoped listing.
- **Workspace encryption key** — separate key used by clients to decrypt secret payloads (never sent to the server).
- **JIT access requests** — time-bound, justification-required access grants with approve/deny/list workflows in dashboard and CLI.
- **Access reviews** — periodic reviews with review items and completion tracking.
- **Approval requests** — gated actions requiring a second approver, configurable TTL (default 24 h).
- **Workspace SSE stream** — real-time events for secret changes, approvals and notifications.

### 3. Encryption & Cryptography

- **AES-256-GCM** for secret values, version keys and workspace keys.
- **Envelope encryption** — workspace master key wraps per-secret data keys; optional envelope encryption mode via `CRYPTENV_ENVELOPE_ENCRYPTION_ENABLED`.
- **Ciphertext versioning** — `v1:` (single-key) and `v2:` (envelope) formats; legacy plaintext values are upgraded on read/write.
- **PBKDF2 key derivation** — optional default derivation (`CRYPTENV_USE_PBKDF2`).
- **Master key rotation** — `MasterKeyRotation` entity and `MasterKeyRotationController` for re-wrapping workspace keys.
- **Cryptographic randomness** — `SecureRandom` for keys, tokens, codes and API keys.
- **Constant-time comparisons** — for token/code/hash verification.

### 4. Secret Management & Lifecycle

- **Secret CRUD** — create, read, update, delete with metadata (description, tags, rotation policy, expiry).
- **Secret versions** — immutable version history (`SecretVersion`) with value preview (masked), rollback to any version.
- **Secret branching** — draft/branch versions (`SecretBranch`, `SecretBranchVersion`) with branch-scoped edits before promoting.
- **Secret references** — link secrets between environments/workspaces (`SecretReference`).
- **Rotation** — manual rotation and policy-driven auto-rotation (`cryptenv rotate`, `cryptenv auto-rotate`), rotation reminders.
- **Lifecycle states** — active, expiring, expired, revoked with a dedicated lifecycle controller.
- **Import / export** — `.env` import, export as `.env`, JSON or `docker-compose` environment block (dashboard + CLI).
- **Bulk scanning** — CLI scan for hardcoded secrets in your repository (`--staged`, `--json`) and git pre-commit hook install.
- **Censored display** — values are masked in the dashboard and only decrypted client-side when explicitly requested.

### 5. Governance & Access Requests

- **Approval workflows** — request approval for sensitive actions; approve/deny with reason; TTL expiry.
- **JIT access** — justification-based, expiring access requests (`jit request/approve/deny/ls`).
- **Access reviews** — create reviews, assign items, record decisions.
- **Role/permission administration** — members management page in the dashboard, permission-based endpoint guards.
- **Security incidents** — incident records linked to findings and audit events with status tracking.
- **Audit trail** — append-only `AuditLog` for auth, secret, workspace, integration and governance actions, filterable by actor, action, resource and time.

### 6. Audit & Compliance

- **Audit log dashboard** (`/audit`) with filters and export-friendly table view.
- **Event stream** — `DomainEvent` + transactional `OutboxEvent` for reliable side effects.
- **Activity audit** of OAuth connections, API key regeneration, MFA changes and login history.

### 7. Automation, Webhooks & Notifications

- **Automation rules** — trigger/action rules (`AutomationRule`) with execution history (`AutomationRun`), toggleable via `CRYPTENV_AUTOMATIONS_ENABLED`.
- **Webhooks** — endpoint management, HMAC-signed deliveries, retry-aware `WebhookDelivery` log, toggleable via `CRYPTENV_WEBHOOKS_ENABLED`.
- **Notification center** — in-app notifications with read state, preferences per channel, toggleable via `CRYPTENV_NOTIFICATIONS_ENABLED`.
- **Delivery channels** — Slack, Discord, Discord webhook, Microsoft Teams, Mattermost, PagerDuty, Opsgenie, Telegram and email (SMTP/Brevo/Resend).
- **Provider sync jobs** — queued sync jobs (`PENDING → RUNNING → SUCCESS / FAILED / DEAD`) with replay and per-provider sync state, visible on the Integrations page.

### 8. Detection, Security Posture & AI Copilot

- **Drift detection** — scheduled scans comparing stored secrets against provider state (`CRYPTENV_DRIFT_CRON`, default `0 30 3 * * *`; staleness `CRYPTENV_DRIFT_STALE_DAYS`, default 30), findings surfaced at `/drift`.
- **Leak detection** — `LeakFinding` records with severity/status workflow at `/leaks`.
- **Security incidents** — created from leak/drift signals, tracked at `/incidents`.
- **Security posture** — aggregate score and recommendations at `/security-health`.
- **AI security copilot (API-only)** — `POST /api/ai/chat` and `GET /api/ai/status`, backed by a local Ollama instance (`cryptenv.ollama.url`, default `http://localhost:11434`, model `llama2`). There is no dashboard screen for it yet.

### 9. Provider Integrations & Sync

- **51-provider catalog** across Source Control, Deployment, Cloud and Notifications.
- **6 native push adapters** (`implements SecretProvider`): GitHub Actions, GitLab, GitLab Self-Managed, Bitbucket, Vercel and Cloudflare.
- **Encrypted token storage** for every other provider — token is encrypted at rest and available to workflows/automation even without a push adapter.
- **Provider configuration UI** — provider-specific fields for GitLab, GitLab Self-Managed, Vercel, Cloudflare and Kubernetes.
- **Brand icons** — every provider card, sync job row and tooling card (Java SDK, Docker/Compose, PostgreSQL) shows its brand mark in the dashboard.
- **Sync jobs** — run syncs, inspect status, replay failed jobs.

Provider catalog by category:

| Category | Providers |
| --- | --- |
| **Source Control (6)** | GitHub, GitLab, Bitbucket, Bitbucket Pipelines, GitLab Self-Managed, GitLab Self-Managed (legacy alias) |
| **Deployment (12)** | Vercel, Netlify, Railway, Fly.io, Render, Heroku, CircleCI, Jenkins, Travis CI, Buildkite, Cloudflare, Kubernetes |
| **Cloud (24)** | AWS, Google Cloud, Azure, DigitalOcean, Doppler, HashiCorp Vault, Terraform Cloud, Supabase, PlanetScale, Hasura Cloud, Postman, Shopify, Twilio, Linear, Bitwarden, 1Password, Ghost CMS, Appwrite, Firebase, Sentry, Notion, Google Drive, Zapier, Checkly |
| **Notifications (9)** | Slack, Discord, Discord Webhook, Microsoft Teams, Mattermost, PagerDuty, Opsgenie, Telegram, Email |

### 10. Clients & Surfaces

#### Dashboard pages (React + Vite)

| Area | Routes |
| --- | --- |
| Public | `/` (landing), `/login`, `/register`, `/verify-email`, `/forgot-password`, `/auth/google/callback`, `/docs/*` |
| Core | `/overview`, `/workspace`, `/members`, `/secrets`, `/secrets/new`, `/secrets/:key/edit`, `/secrets/:key/history` |
| Operations | `/rotation`, `/integrations`, `/drift`, `/security-health`, `/notifications` |
| Governance | `/access-requests`, `/access-reviews`, `/incidents`, `/leaks`, `/audit` (alias `/audit-logs`) |
| Account | `/settings`, `/about` |

The dashboard uses a dark theme (#121212 neutral, #1A1A1A surface, #FFFFFF primary, #B7B7B7 secondary, #6D7CFF tertiary, #374151 border, #FF6B6B error), light font weights, tight tracking, 4/8/12 px radii and 53 px white primary buttons.

#### CLI (`cryptenv-cli`)

| Command | Purpose |
| --- | --- |
| `init` | Initialize `.cryptenv.json` in the project |
| `register`, `login`, `verify-email [email]`, `forgot-password [email]`, `logout` | Account & session management |
| `profile`, `whoami`, `status`, `doctor` | Inspect account, configuration and connectivity |
| `scan [path]` (`--staged`, `--json`) | Scan files for hardcoded secrets |
| `install-hook` | Install a git pre-commit hook that runs `scan --staged` |
| `use`, `envs` | Select and list environments |
| `secrets ls \| get <key> \| set <key> <value> \| delete <key>` | Secret CRUD |
| `secrets import <file>`, `secrets export` | `.env` import/export |
| `secrets versions <key>`, `secrets rollback <key> <version>` | Version history & rollback |
| `secrets rotate <key>`, `secrets auto-rotate <key>` | Manual and policy rotation |
| `workspaces ls`, `workspaces create <name>` (alias `ws`) | Workspace management |
| `project ls`, `project create <name>` | Project management |
| `jit request <justification>`, `jit approve <id>`, `jit deny <id>`, `jit ls` | Just-in-time access |
| `run <command...>` | Run a process with secrets injected as environment variables |
| `completion` | Shell completion |

#### VS Code Extension

- **Secrets Explorer** tree view (`cryptenv-secrets-view`) listing workspaces, environments and secrets with masked values.
- **Commands** (22): `login`, `register`, `logout`, `profile`, `setApiKey`, `setBaseUrl`, `refreshSecrets`, `createWorkspace`, `deleteWorkspace`, `setEncryptionKey`, `createEnvironment`, `deleteEnvironment`, `addSecret`, `editSecret`, `deleteSecret`, `previewSecret`, `copyValue`, `insertKey`, `insertValue`, `verifyEmail`, `resetPassword`.

#### SDKs

| SDK | Package | API highlights |
| --- | --- | --- |
| **Node** | `cryptenv-sdk` | `init`, `refresh`, `refreshEncryptedSecrets`, `get`, `getOrFetch`, `getAll`, `load`, `setSecret`, `deleteSecret`, `listKeys`, `listWorkspaces`, `setActiveWorkspace`, `isInitialized`, `getActiveWorkspace`; config via `CRYPTENV_API_URL`, `CRYPTENV_EMAIL`/`CRYPTENV_PASSWORD`, `CRYPTENV_API_KEY`, `CRYPTENV_TOKEN`, `CRYPTENV_WORKSPACE_ID`, `CRYPTENV_MASTER_KEY` (alias `WORKSPACE_ENCRYPTION_KEY`) or `.cryptenv.json` |
| **Java** | `com.maheshshinde:cryptenv-sdk` (Maven Central: `io.github.maheshshinde9100:cryptenv-sdk`) | `CryptEnvClient` with `init()`, `get(key)`, `listKeys()`; env-based config |
| **Python** | `cryptenv` (>= 3.9) | `CryptEnv()` with `init()`, `get()`, `get_all()`, `load(prefix=, overwrite=)`; resolution order explicit options → env vars → `.cryptenv.json` |

---

## Architecture

### System context

```mermaid
flowchart LR
    subgraph Clients
        D[React Dashboard]
        C[cryptenv-cli]
        V[VS Code Extension]
        NS[Node SDK]
        JS[Java SDK]
        PS[Python SDK]
    end
    subgraph Platform
        A[CryptEnv Core API]
        P[(PostgreSQL)]
        M[SMTP / Brevo / Resend]
    end
    subgraph External
        O[Google OAuth]
        PR[Provider APIs]
        AI[Ollama]
    end
    Clients -->|HTTPS / JSON / SSE| A
    D -->|HTTPS| A
    A --> P
    A --> M
    A <--> O
    A <--> PR
    A <--> AI
```

Clients receive only ciphertext plus the encrypted workspace key; decryption happens client-side with the workspace encryption key.

### Backend modules

```mermaid
flowchart TB
    subgraph Security
        Auth[Auth / JWT / MFA / OAuth / Device Code]
        RL[Rate Limiter / Security Headers / CORS]
    end
    subgraph Core
        Secret[Secrets / Versions / Branches / References]
        WS[Workspaces / Members / Invitations / Projects / Environments]
        Crypto[Crypto / Envelope / Key Rotation]
    end
    subgraph Governance
        Gov[Approvals / JIT / Access Reviews]
        Aud[Audit / Domain Events / Outbox]
    end
    subgraph Operations
        Auto[Automation / Webhooks / Notifications / SSE]
        Det[Drift / Leaks / Incidents / Posture / AI]
        Int[Provider Integrations / Sync Jobs]
    end
    Auth --> WS
    WS --> Secret
    Secret --> Crypto
    Secret --> Aud
    Gov --> Secret
    Auto --> Aud
    Det --> Aud
    Int --> Secret
```

Backend controllers: AccessReview, Ai, Approval, AuditLog, Auth, Automation, DeviceCode, Drift, EmailVerification, Environment, Event, GoogleLegacyCallback, Health, Incident, Invitation, Jit, LeakDetection, MasterKeyRotation, Notification, OAuth, Project, ProviderIntegration, Sdk, SecretBranch, Secret, SecretLifecycle, SecretVersion, SecurityPosture, Sse, Webhook, Workspace.

### Deployment topology

```mermaid
flowchart LR
    U[Browser] -->|HTTPS| V[Vercel Dashboard]
    V -->|REST + SSE| R[Render Docker Web Service]
    R --> DB[(Managed PostgreSQL)]
    R --> MAIL[Brevo / Resend / SMTP]
    R --> GH[GitHub / GitLab / Bitbucket]
    R --> VICT[Vercel / Cloudflare APIs]
    DEV[Developer machines] -->|CLI / VS Code / SDK| R
```

---

## Security Model

### Encryption hierarchy

```mermaid
flowchart TB
    MK[MASTER_ENCRYPTION_KEY<br/>server-side root key] --> WK[Workspace encryption key<br/>one per workspace]
    WK --> SK[Per-secret data key<br/>envelope v2]
    SK --> SV[Secret value<br/>AES-256-GCM]
```

- The server holds `MASTER_ENCRYPTION_KEY` to wrap workspace keys.
- The workspace encryption key is delivered to clients wrapped; clients unwrap it locally and decrypt secret values.
- Passwords: Argon2id (BCrypt verified/migrated). API keys, refresh tokens and verification codes are stored hashed.

### Ciphertext formats

| Prefix | Description |
| --- | --- |
| `v1:` | Value encrypted directly with the workspace key |
| `v2:` | Value encrypted with a per-secret data key, itself wrapped by the workspace key |

### Authentication and authorization

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Core API
    participant DB as PostgreSQL
    C->>A: POST /api/auth/login
    A->>DB: Verify password hash (Argon2id/BCrypt) + lockout counter
    alt MFA enabled
        A-->>C: mfaRequired + mfaToken
        C->>A: POST /api/auth/mfa/verify (TOTP code)
    end
    A->>DB: Store refresh token (hashed) + issue access JWT (jti)
    A-->>C: accessToken + refreshToken
    C->>A: API request with Bearer token
    A->>A: Validate signature, expiry, jti denylist, RBAC
    A->>DB: Load workspace membership + permissions
    A-->>C: Encrypted secret payload
    C->>C: Decrypt locally with workspace key
```

### Email verification

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Core API
    participant M as Mail Transport
    C->>A: POST /api/auth/register
    A->>A: Generate code, store hash (10 min TTL, 5 attempts)
    A->>M: Send verification email
    C->>A: POST /api/auth/email-verification/verify
    A->>A: Match hash, mark verified
```

### Password reset

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Core API
    participant M as Mail Transport
    C->>A: POST /api/auth/forgot-password
    A->>M: Send reset code
    C->>A: POST /api/auth/verify-reset-code
    A-->>C: Single-use resetToken (15 min)
    C->>A: POST /api/auth/reset-password
    A->>A: Update hash, revoke all sessions
```

### Google sign-in

```mermaid
sequenceDiagram
    participant D as Dashboard
    participant A as Core API
    participant G as Google
    D->>A: GET /api/auth/oauth/google/authorize?origin=<dashboard>
    A->>A: Sign state with HMAC-SHA256 (JWT_SECRET)
    A-->>D: 302 to Google consent (openid email profile, offline)
    D->>G: User approves
    G->>A: GET /api/auth/oauth/google/callback?code&state
    A->>G: Exchange code for tokens, fetch profile
    A->>A: Match/create user, link OAuthConnection
    A-->>D: 302 <dashboard>/auth/google/callback#token=…&refreshToken=…
    D->>D: Store session, redirect to /overview
```

Legacy callback `GET /login/oauth2/code/google` is also served for existing Google Console redirect URIs. `GET /api/auth/oauth/google/status` reports whether sign-in is configured; `GET /api/auth/oauth/google/connections` lists linked connections.

---

## Secret Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active: created
    Active --> Updated: new SecretVersion
    Updated --> Active
    Active --> Branched: branch created
    Branched --> Active: merged/promoted
    Active --> Rotating: rotation requested
    Rotating --> Active: rotated (new version)
    Active --> Expiring: nearing expiry
    Expiring --> Expired: TTL elapsed
    Expired --> Rotating: rotated
    Active --> Revoked: deleted/revoked
    Revoked --> [*]
```

---

## Rotation & Approvals

1. A rotation policy (manual or auto) triggers `POST` rotation on a secret.
2. If approvals are enabled (`CRYPTENV_APPROVALS_ENABLED=true`), an `ApprovalRequest` is created with TTL (`CRYPTENV_APPROVALS_TTL_HOURS`, default 24).
3. An approver accepts or rejects; a scheduled sweep marks stale requests `EXPIRED`.
4. On approval, the new value is encrypted, a new `SecretVersion` is stored, audit entries are written, and configured providers/webhooks/notifications are triggered.
5. Master key rotation re-wraps workspace keys under a new master key through `MasterKeyRotation`.

---

## Runtime Injection

- **CLI**: `cryptenv run -- <command>` fetches and decrypts secrets for the active workspace/environment, injects them into the child process environment, runs the command and drops the values on exit.
- **Node SDK**: `await cryptenv.init(); await cryptenv.load()` (or `getAll()` / `get(key)` / `getOrFetch(key, fetcher)`) populates secret access in memory.
- **Python SDK**: `CryptEnv().load()` loads secrets into `os.environ`.
- **Java SDK**: `CryptEnvClient.init(); client.get("KEY")`.
- **Dashboard**: secrets stay masked; explicit preview decrypts client-side only.

---

## Quick Start

### Docker Compose (recommended)

```bash
git clone https://github.com/maheshshinde9100/CryptEnv.git
cd CryptEnv
cp .env.example .env
# Set JWT_SECRET, MASTER_ENCRYPTION_KEY, DB credentials and mail settings
docker compose up --build
```

| Service | URL |
| --- | --- |
| Dashboard | http://localhost:5173 |
| Core API | http://localhost:8080 |
| MailHog UI | http://localhost:8025 |
| PostgreSQL | localhost:5432 (db `cryptenv`, user `cryptenv`, password `cryptenv_password`) |

To run the dashboard dev server on port 3000 instead, run `npm run dev` inside `cryptenv-dashboard` (CORS allows both 3000 and 5173).

Generate secrets for local development:

```bash
openssl rand -base64 32   # JWT_SECRET
openssl rand -base64 32   # MASTER_ENCRYPTION_KEY
```

### Manual setup

1. Start PostgreSQL and create the `cryptenv` database.
2. Copy `cryptenv-core/src/main/resources/application.properties.example` to `application.properties` and fill in values.
3. Run the backend: `cd cryptenv-core && ./mvnw spring-boot:run` (Flyway applies migrations automatically).
4. Run the dashboard: `cd cryptenv-dashboard && npm install && npm run dev`.

---

## Environment Variables

### Core

| Variable | Default | Description |
| --- | --- | --- |
| `DATABASE_URL` | — | JDBC URL, e.g. `jdbc:postgresql://host:5432/neondb?sslmode=require` |
| `DATABASE_USERNAME` / `DATABASE_PASSWORD` | — | Database credentials |
| `JWT_SECRET` | — | HS256 signing key (also keys OAuth state HMAC) |
| `JWT_EXPIRATION` | `900000` | Access token TTL (ms) |
| `JWT_REFRESH_EXPIRATION` | `604800000` | Refresh token TTL (ms) |
| `MASTER_ENCRYPTION_KEY` | — | Server-side root key for wrapping workspace keys; keep stable |
| `CRYPTENV_ENVELOPE_ENCRYPTION_ENABLED` | `false` | Enable envelope (`v2:`) encryption |
| `CRYPTENV_USE_PBKDF2` | `false` | Use PBKDF2 as default key derivation |
| `CRYPTENV_DASHBOARD_URL` | `http://localhost:3000` | Dashboard base URL used in email links and OAuth redirects |
| `CORS_ALLOWED_ORIGINS` | localhost origins | Comma-separated allowed origins |
| `CRYPTENV_OAUTH_ALLOWED_ORIGINS` | — | Additional origins allowed as OAuth `origin` parameter |
| `PORT` | `8080` | HTTP port (Render injects it) |
| `SPRINGDOC_ENABLED` | `false` | Enable Swagger UI / OpenAPI |
| `LOG_LEVEL_ROOT`, `LOG_LEVEL_APP`, `LOG_LEVEL_SECURITY`, `LOG_LEVEL_SQL`, `LOG_LEVEL_BINDER` | `INFO` | Logging levels |

### Mail

| Variable | Description |
| --- | --- |
| `CRYPTENV_MAIL_PROVIDER` | Force a transport: `smtp`, `brevo`, `resend`, `none` |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` | SMTP settings (MailHog locally: host `localhost` / `mailhog`, port `1025`) |
| `BREVO_API_KEY`, `MAIL_FROM` | Brevo API or SMTP relay (use port `2525` — 587 is blocked on Render) |
| `RESEND_API_KEY`, `MAIL_FROM` | Resend transport |
| `SPRING_MAIL_PROPERTIES_MAIL_SMTP_STARTTLS_REQUIRED` | Set `true` for TLS SMTP providers |

Transport selection order: `CRYPTENV_MAIL_PROVIDER` → smtp → brevo → resend → none.

### Google OAuth

| Variable | Description |
| --- | --- |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google OAuth client credentials |
| `GOOGLE_REDIRECT_URI` | Must exactly match the Render hostname: `https://<service>.onrender.com/api/auth/oauth/google/callback` |

### Rate limiting

| Variable | Default | Description |
| --- | --- | --- |
| `RATE_LIMIT_ENABLED` | `true` | Enable token-bucket limiting |
| `RATE_LIMIT_CAPACITY` / `RATE_LIMIT_REFILL` | `120` | General bucket per minute |
| `RATE_LIMIT_AUTH_CAPACITY` / `RATE_LIMIT_AUTH_REFILL` | `30` | Auth bucket per minute |
| `RATE_LIMIT_TRUST_PROXY` | `false` | Trust `X-Forwarded-*` from reverse proxies (Render) |

### Feature toggles

| Variable | Default | Description |
| --- | --- | --- |
| `CRYPTENV_APPROVALS_ENABLED` | `true` | Approval-gated actions |
| `CRYPTENV_APPROVALS_TTL_HOURS` | `24` | Approval expiry |
| `CRYPTENV_WEBHOOKS_ENABLED` | `true` | Webhook delivery |
| `CRYPTENV_NOTIFICATIONS_ENABLED` | `true` | In-app/external notifications |
| `CRYPTENV_AUTOMATIONS_ENABLED` | `true` | Automation rule execution |
| `CRYPTENV_DRIFT_STALE_DAYS` | `30` | Days before a secret is flagged stale |
| `CRYPTENV_DRIFT_CRON` | `0 30 3 * * *` | Drift scan schedule |

### Server & JVM (Docker/Render)

| Variable | Default | Description |
| --- | --- | --- |
| `JAVA_OPTS` | Image profile | JVM flags; **Render dashboard env overrides Dockerfile ENV** |
| `DB_POOL_MAX` / `DB_POOL_MIN` | `5` / `1` | Hikari pool sizing |
| `TOMCAT_THREADS_MAX` / `TOMCAT_THREADS_MIN_SPARE` | `20` / `5` | Tomcat thread limits |
| `TOMCAT_MAX_CONN` / `TOMCAT_ACCEPT` | `100` / `50` | Tomcat connections |
| `SERVER_MAX_HTTP_REQUEST_HEADER_SIZE` | `32KB` | Max request header size |

### AI copilot

| Variable | Default | Description |
| --- | --- | --- |
| `cryptenv.ollama.url` (property/env) | `http://localhost:11434` | Ollama base URL |
| Model | `llama2` | Model used by `/api/ai/chat` |

### Clients

| Client | Variables |
| --- | --- |
| Node SDK / CLI | `CRYPTENV_API_URL`, `CRYPTENV_EMAIL`, `CRYPTENV_PASSWORD`, `CRYPTENV_API_KEY`, `CRYPTENV_TOKEN`, `CRYPTENV_WORKSPACE_ID`, `CRYPTENV_MASTER_KEY` (alias `WORKSPACE_ENCRYPTION_KEY`) |
| Dashboard | `VITE_API_URL` |

---

## Email Verification, Password Reset & Google Sign-In Troubleshooting

- **No verification email arrives** — check the startup logs for the selected mail transport. If no transport is configured the backend logs the verification code instead of sending mail (dev fallback). On Render free instances, outbound SMTP port 587 is blocked: use Brevo SMTP relay on port **2525**, or the Brevo/Resend HTTP APIs.
- **`.env.production` loading** — `cryptenv-core/.env.production` is loaded at startup when present; environment variables already set by the host (Render) take precedence. `.env.production` is gitignored and must never be committed.
- **Email link points to the wrong host** — set `CRYPTENV_DASHBOARD_URL` to the deployed dashboard URL; reset links are built as `<CRYPTENV_DASHBOARD_URL>/forgot-password`.
- **Google sign-in fails with `redirect_uri_mismatch`** — the Google Console authorized redirect URI must exactly match `GOOGLE_REDIRECT_URI`, e.g. `https://<service>.onrender.com/api/auth/oauth/google/callback`. The legacy path `/login/oauth2/code/google` also works.
- **Google sign-in redirects to the wrong dashboard origin** — pass a valid `origin` to `/api/auth/oauth/google/authorize`; it must be in `CORS_ALLOWED_ORIGINS` or `CRYPTENV_OAUTH_ALLOWED_ORIGINS`.
- **401 after long idle** — access tokens expire in 15 minutes by default; refresh with `POST /api/auth/refresh` or raise `JWT_EXPIRATION`.

---

## API Surface

Base URL: `http://localhost:8080` (local) or your deployed host.

| Area | Endpoints |
| --- | --- |
| Health | `GET /health`, `GET /api/health` |
| Auth | `POST /api/auth/register`, `/login`, `/refresh`, `/logout`, `GET /me`, `POST /api-key/regenerate`, `/forgot-password`, `/verify-reset-code`, `/email-check`, `/reset-password`, `/mfa/setup`, `/mfa/enable`, `/mfa/disable`, `/mfa/verify`, `/mfa/step-up`, `/mfa/step-up/verify` |
| Email verification | `POST /api/auth/email-verification/verify`, `POST /api/auth/email-verification/resend`, `GET /api/auth/email-verification/status` |
| Google OAuth | `GET /api/auth/oauth/google/status`, `/api/auth/oauth/google/authorize`, `/api/auth/oauth/google/callback`, `/api/auth/oauth/google/connections`; legacy `GET /login/oauth2/code/google` |
| Device code | `POST /api/auth/device-code/request`, `/approve`, `/poll` |
| SDK | `POST /api/sdk/login`, `GET /api/sdk/secrets/encrypted`, `GET /api/sdk/secrets/{key}`, `GET /api/sdk/secrets/encrypted/{key}`, `GET /api/sdk/workspaces/{workspaceId}/encrypted-secrets-map` |
| Workspaces | `/api/workspaces` — CRUD, members, invitations; `/api/workspaces/{workspaceId}/projects`; `/api/environments` |
| Secrets | `/api/secrets` — CRUD, rotation, import/export; `/api/secrets/{key}/versions`; `/api/secrets/{key}/lifecycle`; `/api/secret-branches` |
| Governance | `/api/approvals`, `/api/jit`, `/api/access-reviews`, `/api/master-key-rotation` |
| Audit & events | `/api/audit-logs`, `/api/events`, SSE stream (`/api/sse`) |
| Detection | `/api/drift`, `/api/leaks`, `/api/incidents`, `/api/security-posture` |
| Automation | `/api/automations`, `/api/webhooks`, `/api/notifications` |
| Integrations | `/api/integrations` — catalog, connect, sync jobs |
| AI copilot | `POST /api/ai/chat`, `GET /api/ai/status` |

Full OpenAPI docs are served at `/swagger-ui` when `SPRINGDOC_ENABLED=true`.

---

## Repository Layout

```
CryptEnv/
├── cryptenv-core/          Spring Boot 3.2 backend (Java 17)
│   ├── src/main/java/com/maheshshinde/CryptEnv/
│   │   ├── controller/     REST controllers (31)
│   │   ├── service/        Business logic, crypto, auth, sync
│   │   ├── model/          JPA entities
│   │   ├── repository/     Spring Data repositories (41)
│   │   ├── provider/       51-provider catalog + native adapters
│   │   ├── security/       JWT, rate limiting, headers, RBAC
│   │   └── config/         Properties and wiring
│   ├── src/main/resources/db/migration/   Flyway migrations (54 files, schema V56)
│   ├── Dockerfile          GraalVM 17 JIT runtime + tuned JVM profile
│   └── pom.xml
├── cryptenv-dashboard/     React 18 + Vite + Tailwind dashboard
│   └── src/assets/integrations/  Local brand SVGs (54)
├── cryptenv-cli/           Node CLI (`cryptenv`)
├── cryptenv-sdk/           Node SDK, Java SDK, Python SDK
├── vscode-extension/       VS Code extension
├── docker-compose.yml
├── docs/assets/
└── README.md
```

---

## Build & Test

```bash
# Backend
cd cryptenv-core
./mvnw test
./mvnw package

# Dashboard
cd cryptenv-dashboard
npm install
npm run lint
npm run build

# CLI
cd cryptenv-cli
npm install
```

Flyway migrations: 54 migration files, current schema version **V56** (`V56__Password_Reset_Attempts.sql`). Hibernate runs with `ddl-auto=validate`.

---

## Deployment

### Backend on Render (Docker)

1. Create a **Web Service** pointing at this repo, root directory `cryptenv-core`, runtime **Docker**. Render deploys the `main` branch.
2. Add the environment variables from the sections above (database URL with `sslmode=require`, `JWT_SECRET`, `MASTER_ENCRYPTION_KEY`, mail, Google OAuth, `RATE_LIMIT_TRUST_PROXY=true`, `CRYPTENV_DASHBOARD_URL` = Vercel URL).
3. Do not commit `.env.production`; configure everything in the Render dashboard.
4. Health check path: `/health` (or `/api/health`). Render provides `PORT`; the entrypoint binds `--server.port=$PORT`.

**JVM memory profile** — the Dockerfile runs GraalVM Community 17 (JIT mode) with absolute limits sized for a 512 MB instance:

```
-Xms64m -Xmx224m -XX:MaxRAM=512m -XX:MaxMetaspaceSize=128m -XX:ReservedCodeCacheSize=24m
-XX:MaxDirectMemorySize=8m -XX:+UseSerialGC -XX:ActiveProcessorCount=1 -XX:TieredStopAtLevel=1
-XX:CICompilerCount=2 -XX:-UsePerfData -XX:+ExitOnOutOfMemoryError -Xss512k
```

- If `JAVA_OPTS` is set in the Render dashboard, it **overrides** the image default — either remove it or set it to this same profile.
- `-XX:+PrintCommandLineFlags` prints the resolved `InitialHeapSize`/`MaxHeapSize` in the deploy log so you can confirm the profile was applied.
- Local verification: cold start in ~45 s, heap committed ~159 MB, working set ~290 MB.
- If the service still restarts on the free 512 MB / 0.1 CPU instance, upgrade to Starter (2 GB).
- Startup on 0.1 CPU takes 45–80 s; keep the health check timeout above 60 s.

### Vercel (Dashboard)

1. Import the repo, set root directory to `cryptenv-dashboard`, framework preset **Vite**.
2. Set `VITE_API_URL` to the Render service URL.
3. Add the Vercel origin to `CORS_ALLOWED_ORIGINS` and `CRYPTENV_OAUTH_ALLOWED_ORIGINS`, and set `CRYPTENV_DASHBOARD_URL` on Render.

---

## Known Limitations

- **AI copilot** is API-only (`/api/ai/chat`, `/api/ai/status`) and requires a reachable Ollama instance; the dashboard has no copilot screen.
- **WebAuthn / passkeys** are not implemented; MFA is TOTP with recovery codes.
- **Machine identity, workload keys and OIDC federated identities** exist as backend models/services without dedicated dashboard management.
- **Native secret push** exists for GitHub Actions, GitLab, GitLab Self-Managed, Bitbucket, Vercel and Cloudflare; the other catalog providers store encrypted credentials for workflows/notifications rather than pushing secrets.

---

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).

## Developer

**Mahesh Shinde**

- GitHub: [@maheshshinde9100](https://github.com/maheshshinde9100)
- npm: [cryptenv-cli](https://www.npmjs.com/package/cryptenv-cli) · [cryptenv-sdk](https://www.npmjs.com/package/cryptenv-sdk)
