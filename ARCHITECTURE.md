# Docr API architecture

This document describes the backend boundary and asynchronous processing visible in the repository. It is an implementation guide, not a claim that every external integration has been verified in a live deployment.

## System overview

```mermaid
flowchart LR
  GH["GitHub"] -->|OAuth / webhooks| API["Express API"]
  UI["Docr web client"] <-->|HTTP / auth| API
  API --> DB[("MongoDB")]
  API --> Q["BullMQ queues"]
  Q --> W["Worker processes"]
  W --> GH
  W --> AI["AI provider"]
  W --> MAIL["Resend"]
  Q <--> R[("Redis")]
  W --> DB
```

## Main responsibilities

- **HTTP API** — Express entry point, route handlers, controllers, middleware, and request validation.
- **Identity and GitHub access** — JWT-based application sessions and GitHub OAuth/token handling.
- **Persistence** — Mongoose models store users, connected repositories, webhook events, jobs, credits, logs, and analytics.
- **Background processing** — BullMQ queues separate webhook/commit handling, documentation generation, patch application, email delivery, and coverage recomputation from request handling.
- **External services** — GitHub API access through Octokit, AI generation through the configured OpenAI client, email delivery through Resend, and Redis as the queue backend.

## Asynchronous job flow

```mermaid
flowchart TD
  A["GitHub webhook received"] --> B["Validate and persist event"]
  B --> C["Enqueue commit processing"]
  C --> D["Fetch commit context and diff"]
  D --> E["Enqueue documentation generation"]
  E --> F["Build generation context"]
  F --> G["Generate proposed documentation changes"]
  G --> H["Enqueue patch application"]
  H --> I["Apply changes through GitHub API"]
  I --> J["Enqueue notification"]
  J --> K["Send email"]
```

The queues are coordinated through Redis. Workers should be run alongside the API process; starting the HTTP server alone does not process queued work.

## Repository map

The backend is organized around these areas:

| Area | Responsibility |
| --- | --- |
| `config/` | Runtime configuration |
| `controllers/` | HTTP request handling |
| `middleware/` | Authentication and request middleware |
| `models/` | Mongoose persistence models |
| `routes/` | HTTP route registration |
| `services/` | Application and integration logic |
| `lib/` | Database, Redis, queue, and documentation-generation helpers |
| `workers/` | Background job processors |

## Local dependencies

The package manifest exposes a TypeScript development command and a TypeScript build. A local environment also needs the services used by the selected features:

- MongoDB
- Redis
- GitHub OAuth application and webhook configuration
- AI provider credentials
- Resend credentials

Copy the repository's environment example and use the exact variable names defined there and in the configuration modules. Never commit secrets.

## Local workflow

```bash
pnpm install
cp .env.example .env
pnpm dev
```

Run the worker entry points defined by the repository in a separate process. For a production build, use `pnpm build`; the package currently uses `tsx index.ts` for its start script.

## Important implementation notes

- A queued job being accepted is not the same as the job completing successfully.
- GitHub write operations require valid token scopes and repository permissions.
- AI-generated patches should be treated as proposed changes and validated before applying.
- The package manifest currently defines a placeholder test script that exits with an error; do not report a passing automated test suite until real tests are configured and run.
- Verify endpoint paths against the route source before publishing API examples; this document intentionally describes the system flow rather than duplicating a potentially stale endpoint inventory.
