# Project Requirements Document: codeguide-multiplatform-scraper

## 1. Project Overview

codeguide-multiplatform-scraper is a Next.js 14–based starter kit extended into a full-featured multi-platform scraping engine. It provides a secure user experience with Clerk authentication, a Supabase/PostgreSQL database managed by Sequelize, and a Stripe subscription system for usage-based billing. The main goal is to let developers spin up a production-ready scraping service quickly, without reinventing user management, payment flows, or frontend scaffolding.

The scraping engine handles job creation, background processing, progress tracking, and result storage. Users can launch scraping tasks, monitor them in real time via a React dashboard, and pay based on the `tokens_consumed` metric. By relying on Redis/BullMQ for queuing and Sequelize for data modeling, the platform remains scalable, maintainable, and easy to extend with AI-driven data enrichment in later phases.

**Key Objectives & Success Criteria**
- Enable authenticated users to create, view, and delete scraping jobs from a web dashboard.
- Process scraping tasks asynchronously, update job status, and store results reliably.
- Correctly track and bill users for their scraping activity via Stripe.
- Ensure the system responds quickly (API <200 ms for listing, <500 ms for job creation) and scales to hundreds of concurrent jobs.

## 2. In-Scope vs. Out-of-Scope

### In-Scope (Version 1)
- User registration, login, and session management via Clerk.
- RESTful API routes under `app/api/scraping/` protected by Clerk middleware.
- Sequelize models and migrations for `ScrapeJob` and `ScrapeResult` in a new `scraping/` folder.
- Background job queuing with Redis and BullMQ, and a worker process for running scraping tasks.
- Joi-based validation in API routes to enforce correct request payloads.
- Frontend dashboard built with Next.js (App Router), Tailwind CSS, shadcn/ui, React Hook Form, Zod, and TanStack React Query.
- Stripe integration to bill users based on `tokens_consumed`, including webhook handling.
- Environment-based configuration with `.env.example` for database, Redis, Stripe, and external API keys.

### Out-of-Scope (Later Phases)
- AI-driven enrichment pipelines (e.g., OpenAI sentiment analysis) beyond placeholders.
- Support for multiple scraping providers; initially integrate only WAHA API or a single Chrome Extension endpoint.
- Advanced scheduling features like cron expressions or recurring jobs.
- Bulk export/import of results (CSV/Excel).
- Mobile‐native or desktop app interfaces.
- Multi-organization (multi-tenant) billing beyond per-user subscriptions.

## 3. User Flow

When a new user arrives, they land on the public homepage and click **Sign Up** or **Log In**. Clerk handles registration and authentication. After signing in, the user is redirected to the **Dashboard**, which features a left sidebar for navigation (e.g., **Create Job**, **Jobs**, **Billing**) and a main content area.

To create a scraping job, the user selects **Create Job**, fills out a form—specifying target URLs, extraction rules, and any optional parameters—and submits. The form posts to `POST /api/scraping/jobs`, which validates input, records a new `ScrapeJob` (status: `pending`), and enqueues the job. On the **Jobs** page, the user sees a table of all jobs with statuses (`pending`, `running`, `completed`, `failed`). Clicking a job row opens a detail view showing a progress bar, token usage, and a result table. The UI polls `GET /api/scraping/jobs/:id` via React Query for real-time updates. After completion, users can delete jobs or download results.

## 4. Core Features

- **Authentication & Authorization**: Clerk for user signup, login, session handling, and protecting all scraping API routes.
- **Scraping Job API**: CRUD endpoints for `ScrapeJob` and `ScrapeResult` under `app/api/scraping/jobs` with Joi validation.
- **Data Modeling**: Sequelize models and migrations for `ScrapeJob` (fields: `id`, `userId`, `config`, `status`, `tokensConsumed`, `createdAt`, `updatedAt`) and `ScrapeResult` (`id`, `jobId`, `data`, `createdAt`).
- **Queue & Worker**: Redis-based BullMQ queue (`scrapingQueue`) and a standalone Node worker that processes jobs, updates status, saves results, and tracks tokens.
- **Frontend Dashboard**: Next.js pages/components using shadcn/ui, React Hook Form + Zod for forms, and TanStack React Query for data fetching and polling.
- **Payment Integration**: Stripe subscription and metered billing tied to `tokensConsumed`, including webhook endpoint for usage reconciliation.
- **Environment Configuration**: Centralized `.env` variables for database URL, Redis URL, Stripe keys, WAHA API keys, and worker settings.

## 5. Tech Stack & Tools

- **Frontend**: Next.js 14 (App Router), React 18, TypeScript.
- **UI & Styling**: Tailwind CSS, shadcn/ui (prebuilt components).
- **State & Data Fetching**: TanStack React Query (for polling), React Hook Form + Zod (for form validation).
- **Authentication**: Clerk.
- **Backend**: Next.js API Routes, Node.js 18+, TypeScript.
- **Database**: Supabase (PostgreSQL) with Sequelize ORM.
- **Queue**: Redis + BullMQ.
- **Validation**: Joi (for server request schemas).
- **Payment**: Stripe Node SDK, webhooks.
- **AI (Optional)**: OpenAI SDK for future enrichment.
- **IDE & Plugins**: VS Code, ESLint, Prettier, (optional) Cursor, Windsurf.

## 6. Non-Functional Requirements

- **Performance**: API endpoints must respond within 200 ms for queries and 500 ms for job creation under normal load. Background workers should begin processing new jobs within 1–2 seconds of enqueue.
- **Scalability**: Support at least 100 concurrent users and 1,000 queued jobs; workers should be horizontally scalable.
- **Security**: All traffic over HTTPS; API routes protected via Clerk; enforce Supabase Row-Level Security (RLS) so users only access their own data; secure handling of environment variables.
- **Compliance**: GDPR-ready (user data deletion workflows), leverage Stripe’s PCI-compliant infrastructure for payments.
- **Usability**: Dashboard pages load in under 2 seconds on standard broadband; responsive design for tablets and desktops.

## 7. Constraints & Assumptions

- **Environment**: Node.js >=18, Next.js 14, a running Redis instance, a Supabase project, and a Stripe account.
- **Dependencies**: Clerk, Supabase, Redis, BullMQ, Stripe, and Sequelize must be available and correctly configured.
- **Assumptions**: WAHA API keys (or equivalent scraping endpoint) will be provided; developers will follow the existing `.env.example` pattern; background worker runs as a separate process via `npm run worker`.

## 8. Known Issues & Potential Pitfalls

- **External API Rate Limits**: The WAHA API may throttle requests. Mitigate with retry logic and exponential backoff in the worker.
- **Redis Memory Constraints**: Large job queues may exhaust Redis memory. Monitor usage and consider Redis cluster or eviction policies.
- **RLS Misconfigurations**: Incorrect Supabase policies can block queries. Write tests to confirm each user can only see their records.
- **Webhook Reliability**: Stripe webhooks can retry or fail. Verify payload signatures and implement idempotent processing.
- **Job Timeouts & Errors**: Scraping tasks may hang. Set a max timeout per job and mark long-running jobs as `failed` with proper error logging.

**Mitigation Guidelines**: integrate Sentry or a similar error‐tracking tool for the API and workers; include unit and integration tests for critical flows (API routes, queue processing, billing). Ensure `.env.example` is always up to date with required variables. Monitor service metrics (response times, queue lengths, error rates) to catch issues early.