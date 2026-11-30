# Care Compass

**A care scheduling platform that keeps a vulnerable person's care on track, even when the staff, providers and family around them change.**

![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs) ![React 19](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white) ![TypeScript strict](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white) ![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-Postgres_+_RLS-3ECF8E?logo=supabase&logoColor=white) ![MIT licence](https://img.shields.io/badge/licence-MIT-blue)

Built by a team of five for a real client brief, as a University of Melbourne software project (COMP30022).

**[Open the app →](https://care-compass-test.vercel.app/sign-in)**

![Family dashboard showing today's care, overdue items and recent activity](docs/readme/family-home.png)

<sub>Every name, record and dollar figure in these screenshots is synthetic.</sub>

## The problem

People with special needs, and many older people, often cannot manage or check their own care. They rely on a rotating group of carers, providers and relatives, over decades. Things slip:

- Recurring needs, such as dental visits, medication reviews or a new toothbrush head, get forgotten or re-entered every year.
- Records disappear when a care provider is replaced, a parent dies or a Power of Attorney changes.
- Funding from several sources is spent with little visibility, and nobody is warned before it runs out.

**Why we built it:** the person receiving care should be safeguarded no matter who is on shift. That means a schedule that never expires, proof of who did what and when, and early warning when care or money is at risk. Our users include family members aged 55 to 80 and carers sharing a laptop, so it also has to be plain and forgiving.

## What it does

Three role-based dashboards share one source of truth.

| Role | What they can do |
|---|---|
| **Family** | Schedule one-off or perpetually recurring care, see what is done, planned or overdue, see who is on duty, manage budgets and documents, move to a different provider without losing history |
| **Carer** | See their shifts and assigned clients, read care notes, tick off tasks with their name and time recorded, get shift notifications |
| **Organisation admin** | Manage staff and clients, roster shifts with overlap warnings, see overdue care across every client |

Also included:

- **Budget tracking** per funding source (for example NDIS or government), with automatic deductions, email warnings at 75%, 85% and 100% used, and CSV export.
- **Pending costs:** care is never blocked by money. A cost a budget cannot cover is held, flagged and paid when funds arrive.
- **Lifetime records:** documents, completion history and an append-only audit log.
- **Scheduled emails** for budget thresholds, pending costs and overdue care.

## See it in action

One task, followed across all three roles: a carer ticks off a physiotherapy session, the family sees who did it, the budget is charged, and the admin reviews overdue care.

![Animated walkthrough of the carer, family and admin dashboards](docs/readme/demo.gif)

## Screenshots

### Family

| Week calendar with carers on duty | Budget by funding source |
|---|---|
| ![Week calendar](docs/readme/family-calendar.png) | ![Budget](docs/readme/family-budget.png) |
| **Care log: who did what, and when** | **Client details** |
| ![Care log](docs/readme/family-care-log.png) | ![Client details](docs/readme/family-client-info.png) |

### Carer

![Carer home with today's shifts and notifications](docs/readme/carer-home.png)

### Organisation admin

| Overdue care across all clients | Shift rostering |
|---|---|
| ![Admin home](docs/readme/admin-home.png) | ![Rostering](docs/readme/admin-manage.png) |

## Tech stack

| Area | Tools |
|---|---|
| Frontend | Next.js 16 (App Router, Server Components, Server Actions), React 19 with the React Compiler, TypeScript (strict) |
| UI | Tailwind CSS v4, shadcn/ui, lucide icons, design tokens taken from our Figma foundations |
| Backend | Supabase: Postgres, Auth, Storage, Row Level Security, SQL functions and triggers |
| Validation | Zod |
| Email and jobs | Resend, cron-triggered API routes |
| Testing | Vitest, Testing Library, pgTAP, Playwright, axe |
| Delivery | GitHub Actions, Docker, ESLint, Prettier, commitlint, Dependabot |
| Collaboration | Figma, Jira, Confluence |

## Architecture

```mermaid
flowchart LR
  B[Browser] --> P["Next.js proxy<br/>session refresh"]
  P --> UI["Role dashboards<br/>Family / Carer / Admin"]
  UI --> C["Server contracts<br/>src/server/**"]
  C -->|"queries run as the signed-in user"| DB[("Postgres<br/>Row Level Security")]
  C --> S[("Private file storage")]
  CR[Cron] --> J[Background jobs]
  J -->|service role| DB
  J --> E[Resend email]
```

Key decisions:

- **The database is the security boundary.** Hiding a button is only a convenience. Row Level Security decides who can read or write each row.
- **One data-access layer.** Screens call typed contract functions, never the database directly (enforced by lint). The same contracts served mock data while we built the UI first, then Supabase when we wired it up.
- **Recurring events are computed, not copied.** A care event stores its rule once. Occurrences are worked out on read, with separate records for exceptions and completions, so a schedule can run for a lifetime.
- **One timezone rule.** All business logic uses `Australia/Melbourne`, including daylight saving changes.

## Challenges and how we solved them

| Challenge | What we did | Result |
|---|---|---|
| **Pages slowed to a crawl at scale.** With 500 recurring events per client, the Home page took about 65 seconds because every read expanded all history before filtering | Profiled it, then rewrote the recurrence engine to jump straight to the requested date range and to count past occurrences without building them | Home page p95 of 822 ms on a 50-client test set, measured locally ([report](docs/PERFORMANCE_REPORT.md)) |
| **Two-factor could be bypassed.** Our own audit found 2FA was checked only by the app, so an admin password alone still worked against the data API | Moved the check into the database functions behind every admin permission | A password-only admin session gets no admin access |
| **Auth emails were broken although tests passed.** Reset and invite links failed, because no test opened a real email | Fixed both flows and added tests that read the message from a local mail server and follow the link | Both journeys are tested end to end |
| **Credentials could land in the URL** if someone submitted a sign-in form before the page finished loading | Made every auth form submit by POST | Passwords stay out of URLs and history |
| **Five people changing one database and shared code.** Long-lived dashboard branches exposed clashes late, including two migrations with the same version | Moved to short feature branches off `main`, one schema change per table at a time, additive migrations only | Conflicts surface per feature, not in bulk |
| **Date and time bugs.** Daylight saving and tests that failed only near certain hours | Centralised recurrence and timezone logic, and pinned the clock in tests | Repeatable results at any time of day |

**Still to improve:** an [accessibility audit](docs/ACCESSIBILITY_REPORT.md) passed the keyboard journeys but found colour-contrast issues in calendars, date pickers and avatars. The fixes are documented and not yet made.

## Security and privacy

This is health and financial information about vulnerable people, so access control was designed in, not added later.

| Control | How it works |
|---|---|
| **Authentication** | Supabase Auth with email and password. Passwords are hashed by Supabase and never stored by the app |
| **JWT sessions** | Signed JSON Web Tokens with refresh-token rotation, held in `HttpOnly`, `SameSite=Lax` cookies (`Secure` in production) so page scripts cannot read them |
| **Two-factor authentication** | Authenticator-app (TOTP) codes are mandatory for admins. The database also checks the token's assurance level (`aal2`), so calling the API directly cannot skip it. Family and carer accounts do not use 2FA |
| **Row Level Security** | Enabled on every table. Organisations cannot see each other's data, carers see only clients they are rostered with and can edit only during an active shift |
| **Encryption** | In transit with TLS, with HSTS sent on every route. At rest, hosted Supabase encrypts the database and files with AES-256. The app does not add its own field-level encryption |
| **Private documents** | Files live in a private bucket with type and size limits, and are opened through links that expire after 60 seconds |
| **Audit trail** | Append-only: database triggers reject updates and deletes |
| **Secrets** | The service-role key is limited to background jobs by a lint rule, and a CI check keeps it out of the browser bundle |
| **Job endpoints** | Protected by a shared secret compared in constant time |
| **Verification** | pgTAP and integration regression tests for access rules, with a generated [permission matrix](docs/security/PERMISSION_MATRIX.md) |

## How we worked

- **Plan first:** requirements traced to features, each with acceptance criteria, a test plan and a decision log.
- **Tests first:** test titles carry the feature and acceptance-criterion ID. Coverage spans unit, component, database, integration and end-to-end tests.
- **UI first, in parallel lanes:** screens were built against fixtures, then connected to the real backend without redesign.
- **Reviewed changes:** feature branches, pull requests and Conventional Commits.

## Getting started

Requires Node 22, [Docker](https://docs.docker.com/get-docker/) and a recent [Supabase CLI](https://supabase.com/docs/guides/cli/getting-started) (`brew install supabase/tap/supabase`).

```bash
npm install
supabase start          # starts the local Postgres/Auth/Storage stack
supabase status -o env  # prints API_URL, ANON_KEY, SERVICE_ROLE_KEY, ...
```

Copy `.env.example` to `.env.local` and fill in `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` and `SUPABASE_SERVICE_ROLE_KEY` from that output (never commit `.env.local`). Add `DATA_SOURCE=supabase` to use the database; without it, development runs on built-in mock data. Then:

```bash
supabase db reset       # applies migrations and loads the demo data
npm run db:seed         # uploads the placeholder documents
npm run dev             # http://localhost:3000
```

Demo accounts for each role are listed in [`docs/SEED_DATA.md`](docs/SEED_DATA.md). The data is dated around 30 November 2026.

### Checks

```bash
npm run verify               # lint, typecheck, format check, unit tests
supabase test db             # pgTAP database tests
npm run test:integration     # integration tests (local stack)
npm run test:e2e             # Playwright (local stack only)
npm run db:types             # regenerate database types
```

Query Supabase only through `src/lib/supabase/server.ts` or `src/lib/supabase/browser.ts`, which run as the signed-in user so RLS stays the authorisation boundary. `src/server/jobs/supabase-admin.ts` is the only service-role client.

## Project docs

The repository is run from a documented plan. Start with [`CLAUDE.md`](CLAUDE.md), the working rules for the team.

| File | What it's for |
|---|---|
| [`PRD.md`](PRD.md) | Product requirements and traceability |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Directory layout, data model, engineering standards |
| [`DEVELOPMENT_PLAN.md`](DEVELOPMENT_PLAN.md) | Backlog and feature cards |
| [`DECISIONS.md`](DECISIONS.md) | Open questions, answered decisions, controlled changes |
| [`TESTING.md`](TESTING.md) | Testing strategy and standards |
| [`PROGRESS.md`](PROGRESS.md) / [`SESSION_STATE.md`](SESSION_STATE.md) | Project status (`node scripts/plan-status.mjs`) |

Per-feature documents live under [`docs/development/`](docs/development/).

## Licence

[MIT](LICENSE)
