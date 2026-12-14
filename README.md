# LLM Arena

LLM Arena sends one prompt to up to three free AI models, streams their answers independently, and lets the user vote for the best response. Persisted server measurements and real votes build global and personal leaderboards.

V1 proves the product. V2 hardens the backend around trust, concurrency, failure, observability, verification, data lifecycle, database performance and delivery.

## Architecture

```mermaid
flowchart TD
  User[Browser] --> Clerk[Clerk authentication]
  Clerk --> Arcjet[Arcjet policy for the requested surface]
  Arcjet --> Route[Next.js Arena backend]
  Route --> A[Model stream A]
  Route --> B[Model stream B]
  Route --> C[Model stream C]
  A --> Recorder[Server recorder]
  B --> Recorder
  C --> Recorder
  Recorder --> DB[(PostgreSQL)]
  DB --> Threads[Private and shared threads]
  DB --> Board[SQL leaderboard]
  Route --> Logs[Structured logs]
  Recorder --> PostHog[PostHog analytics]
```

Each model has its own HTTP request and SSE stream. One slow or failed model does not hold the other lanes open. The server claims the thread, turn and message row before calling OpenRouter, records checkpoints while reading the upstream stream, and sends a final authoritative metrics frame to the browser.

The browser can display live estimates but cannot choose persisted answer content, status, TTFT, token counts or speed. Retries reuse one message row and increment its attempt number, so a stale stream cannot overwrite a newer attempt.

## Privacy and sharing

Threads are private by default. `/arena/{threadId}` is owner only. Sharing creates a 256 bit token and stores only its SHA 256 hash. The public `/share/{token}` page is read only and marked `noindex`. Unshare revokes the copied URL immediately, sharing again rotates it, and thread deletion cascades through its turns, messages, votes and share record.

## Protection and operations

Clerk owns identity. Every mutation checks ownership on the server. Arcjet uses separate limits and policies for model inference, writes and anonymous public reads. Structured logs carry request, thread, turn, message, model and attempt correlation fields. PostHog receives product events and model measurements, but analytics failures never fail a generation.

## Stack

Next.js 16 App Router, React 19, TypeScript, PostgreSQL, Prisma 7, Clerk, OpenRouter, Arcjet, PostHog, Tailwind CSS 4 and Vitest.

## Local setup

Use Node 24 and pnpm 11.

```bash
pnpm install
cp .env.example .env.local
pnpm prisma migrate deploy
pnpm dev
```

Fill every application variable in `.env.example`. `TEST_DATABASE_URL` must point at a database different from `DATABASE_URL`. Database tests create and delete rows and refuse to run when the two URLs match.

## Verification

```bash
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test:unit
pnpm test:db
pnpm build
```

GitHub Actions runs each quality gate. Database tests receive a fresh PostgreSQL service container and apply committed migrations before Vitest starts. Visible behavior is still checked using [the manual browser pass](docs/manual-pass.md).

## Current deployment

The public portfolio demo runs at [llm-arena-iota.vercel.app](https://llm-arena-iota.vercel.app). It is intentionally a demonstration environment, not a claim of production scale. Free OpenRouter models can be temporarily busy or rate limited, and one failed lane does not fail the other model streams.

## Deployment

Vercel's Git integration deploys the app: every push to `main` creates a Production deployment, and every pull request gets a Preview. GitHub Actions still runs every quality gate, but it no longer deploys.

Vercel runs the `vercel-build` script. On Production deployments it applies pending migrations with `prisma migrate deploy` before building, so the demo database always matches the deployed code. Preview deployments never touch the schema, so a migration must stay backward compatible with the code already running, as described in [ADR 0007](docs/adr/0007-compatible-preview-migrations.md).

The demo uses isolated staging services and Clerk development or test credentials, alongside staging PostgreSQL, Arcjet and PostHog configuration. A custom domain and a Clerk Production instance are not required for this portfolio target.

Repository settings and required secrets are listed in [the operations runbook](docs/runbook.md). The measured capacity baseline is intentionally conservative: the dedicated Hobby Preview completed one three-stream turn correctly, but exceeded the chosen latency budget at concurrency 1, so no higher capacity is claimed. Methodology and exact results live in [the capacity report](docs/capacity.md).

## Important tradeoffs

The system keeps synchronous independent streams because streaming is the product and no measured bottleneck has justified a queue. The leaderboard moved into one SQL aggregation after measurement showed that transferring every vote to Node was the actual cost. It deliberately has no cache yet because the measured query is acceptable and stale rankings would add complexity without evidence.

## Known limitations and future improvements

Abandoned generation cleanup currently uses message age through `createdAt`. A future maintenance change could use an explicit heartbeat or lease such as `lastActivityAt` or `leaseExpiresAt` when measured workloads justify the additional writes and lifecycle state.

Conversation history sent to a model is assembled by the client from the visible thread state. Rebuilding that history on the server from persisted turns would strengthen the trust boundary, but no current correctness failure justifies adding it during V2 closure.

The free OpenRouter catalog is operationally variable. A model can return a transient `429` or provider busy response even when it appears in the live catalog. The Arena treats this as a per lane failure, keeps successful lanes usable and offers an explicit retry.

Architecture decisions are recorded under [`docs/adr`](docs/adr). The V1 build record is [scope.md](docs/scope.md), and the V2 engineering hardening record is [scope-v2.md](docs/scope-v2.md).
