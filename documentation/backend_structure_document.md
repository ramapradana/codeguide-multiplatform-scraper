# Backend Structure Document for codeguide-multiplatform-scraper

This document lays out the backend setup for the multi-platform scraping engine built on the `codeguide-multiplatform-scraper` starter. It explains how each piece fits together, from the database to the job queue, so anyone can understand how data flows, where services run, and how everything stays secure and scalable.

## 1. Backend Architecture

Overall, the backend follows a **modular, stateless API** pattern with a clear separation of concerns:

• Next.js API routes act as a thin HTTP layer.  
• A dedicated `scraping/` domain folder holds controllers, services, models, and queue definitions.  
• Controllers handle request validation and call services.  
• Services contain business logic: talking to the database, pushing jobs to the queue, calling external APIs.  
• BullMQ (with Redis) manages background workers that run scraping tasks outside of the user’s HTTP request.

Design patterns and frameworks used:

• **Next.js 14 (App Router)** – built-in API routing, server-side rendering.  
• **Controller-Service-Model** separation – keeps code organized and testable.  
• **Sequelize ORM** – programmatic schema definitions and migrations.  
• **BullMQ + Redis** – reliable, retryable, scalable background jobs.

How it supports key goals:

• **Scalability:** Stateless API routes can scale horizontally (more server instances). Workers can be added independently to handle higher scraping load.  
• **Maintainability:** Clear folder structure and domain boundaries make it easy to find and update code.  
• **Performance:** Short-lived HTTP requests hand off heavy work to background jobs. Redis speeds up queue operations.  

## 2. Database Management

We use a relational database to keep job data structured and consistent.

• **Type:** SQL (relational)  
• **System:** Supabase (managed PostgreSQL)  
• **ORM:** Sequelize for defining models, running migrations, and querying data.

Data organization and access:

• **ScrapeJob** table stores high-level job info (owner, status, parameters, token usage).  
• **ScrapeResult** table keeps individual results per job, in a JSONB column for flexibility.  
• **Row Level Security (RLS):** Supabase policies ensure each user sees only their own jobs and results.  
• **Migrations:** Sequelize migrations version and apply schema changes in a controlled way.  

## 3. Database Schema

### Human-readable overview

**ScrapeJob:**
- Unique ID  
- Reference to the user who created it  
- A set of input parameters (sites to scrape, filters)  
- Current status (`pending`, `running`, `completed`, `failed`)  
- Total tokens consumed (for billing)  
- Timestamps for creation and updates

**ScrapeResult:**
- Unique ID  
- Reference to the parent ScrapeJob  
- Raw or filtered data stored as JSON  
- Timestamp when the result was saved

### SQL Definition (PostgreSQL)

```sql
CREATE TABLE "ScrapeJobs" (
  id SERIAL PRIMARY KEY,
  user_id UUID NOT NULL,
  parameters JSONB NOT NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'pending',
  tokens_consumed INTEGER NOT NULL DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
  FOREIGN KEY (user_id) REFERENCES auth.users(id)
);

CREATE TABLE "ScrapeResults" (
  id SERIAL PRIMARY KEY,
  job_id INTEGER NOT NULL,
  data JSONB NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
  FOREIGN KEY (job_id) REFERENCES "ScrapeJobs"(id) ON DELETE CASCADE
);
```

## 4. API Design and Endpoints

We follow a RESTful approach under `/api/scraping/jobs`.

• **POST /api/scraping/jobs**  
  Purpose: Create a new scraping job.  
  Flow: Authenticate with Clerk → validate input with Joi → call controller → enqueue job → respond with job ID and status.

• **GET /api/scraping/jobs**  
  Purpose: List all jobs for the signed-in user.  
  Flow: Authenticate → fetch jobs from DB → return list.

• **GET /api/scraping/jobs/:id**  
  Purpose: Fetch details and current status of a specific job.  

• **PATCH /api/scraping/jobs/:id**  
  Purpose: Update job parameters or cancel a pending job.  

• **DELETE /api/scraping/jobs/:id**  
  Purpose: Remove a job and its results.

Key points:

• All endpoints are protected by Clerk middleware.  
• Joi schemas enforce correct payload structure before any business logic runs.  
• Controllers orchestrate calls to services, keeping routes thin.

## 5. Hosting Solutions

We rely on managed cloud services to reduce operational overhead:

• **Next.js + API Routes:** Hosted on Vercel, giving us global edge servers, automatic SSL, and zero-config deployments.  
• **Database:** Supabase’s hosted PostgreSQL cluster, with daily backups and built-in RLS.  
• **Redis:** Upstash (serverless Redis), eliminating the need to manage servers while offering pay-as-you-go scaling.  
• **Worker Process:** Packaged in Docker and deployed to AWS Fargate (ECS), so we can spin up or down based on queue depth.

Benefits:

• **Reliability:** SLAs from Vercel, Supabase, Upstash, and AWS ensure high uptime.  
• **Scalability:** Each component auto-scales: Vercel for web/API, Fargate for workers, Upstash for Redis.  
• **Cost-effectiveness:** Pay only for what you use—lower bills in off-peak times.

## 6. Infrastructure Components

These pieces work together to keep things fast and resilient:

• **Content Delivery Network (CDN):** Vercel’s edge network caches static assets and API responses.  
• **Load Balancer:** Managed by Vercel for web/API traffic; AWS’s Application Load Balancer for worker health checks.  
• **Caching & Queue:** Redis (Upstash) holds job queues and can also cache hot data if needed.  
• **Background Workers:** BullMQ workers pick jobs from Redis and run them in Fargate containers.  
• **External APIs:** OpenAI and Stripe are called as needed—these are SaaS integrations.

Flow at runtime:
1. User makes an API call → hits Vercel edge server.  
2. API route enqueues a job in Redis.  
3. Fargate worker sees the job, scrapes data, writes results back to Postgres.  
4. Frontend polls job status via API → data served from PostgreSQL or cached edge response.

## 7. Security Measures

To keep user data safe and meet compliance needs:

• **Authentication:** Clerk handles registration, login, sessions, and protects all `/api/scraping/*` routes.  
• **Authorization:** Supabase Row Level Security ensures each user only reads/writes their own rows.  
• **Input Validation:** Joi schemas stop malformed or malicious requests at the door.  
• **Encryption:** All network traffic is TLS-encrypted. Supabase and Upstash encrypt data at rest by default.  
• **Environment Variables:** No secrets in code—keys for Supabase, Redis, Stripe, and OpenAI live in a secure vault.  
• **Error Monitoring:** Sentry (or similar) captures unexpected failures in both API routes and worker processes.

## 8. Monitoring and Maintenance

We track health and performance with a combination of logs, metrics, and alerts:

• **Vercel Analytics & Logs:** Monitors API latency, error rates, and deployment status.  
• **Supabase Dashboard:** Displays query performance and database health.  
• **Redis Metrics (Upstash):** Shows queue depth, command rates, latency.  
• **Worker Logs & Metrics:** Collected via CloudWatch (for Fargate) or a centralized logging service.  
• **Error Tracking:** Sentry captures stack traces, user context, and performance issues.

Maintenance strategy:

• **Dependency Updates:** Regularly update Next.js, Sequelize, BullMQ, etc., via automated pull requests.  
• **Backup & Restore:** Supabase handles nightly backups. Periodic restore tests ensure data safety.  
• **Load Testing:** Simulate high scraping loads quarterly to validate autoscaling settings.

## 9. Conclusion and Overall Backend Summary

This backend uses industry-standard building blocks—Next.js on Vercel, Supabase, Redis with BullMQ, and managed SaaS for auth and payments—to deliver a **scalable, maintainable, and secure** scraping engine. Background jobs keep the API responsive, a clear folder structure makes development straightforward, and managed hosting strips away most operational work. With this setup, your team can focus on improving scraping logic and user experience, while the infrastructure quietly scales and secures itself under the hood.