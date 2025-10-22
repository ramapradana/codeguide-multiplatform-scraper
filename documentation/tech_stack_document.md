# Tech Stack Document for `codeguide-multiplatform-scraper`

This document explains in clear, everyday language the technologies chosen to build and run the `codeguide-multiplatform-scraper` starter kit and its extended multi-platform scraping engine. Each section describes the role of the technology, why it was chosen, and how it contributes to the overall project.

## 1. Frontend Technologies

We want the user dashboard to feel snappy, look modern, and be easy to maintain. Here’s how we achieve that:

- **Next.js 14 (App Router)**
  • Provides the foundation for both pages and API routes in one framework.  
  • Delivers fast server-side rendering (SSR) and static site generation (SSG) for better performance and SEO.  
- **React**
  • Powers the interactive parts of our user interface.  
  • Encourages component-based design, making it easy to reuse UI pieces.  
- **Tailwind CSS**
  • A utility-first CSS framework that speeds up styling with prebuilt classes.  
  • Keeps CSS consistent across the app and reduces custom style code.  
- **shadcn/ui**
  • A library of ready-made React components built on Tailwind CSS.  
  • Accelerates the design of forms, tables, buttons, and other common elements.  
- **TanStack React Query**
  • Manages data fetching, caching, and updating UI when data changes.  
  • Makes polling for job status (e.g., `/api/scraping/jobs/:id`) effortless and efficient.  
- **React Hook Form + Zod**
  • Simplifies form state management and validation in the dashboard.  
  • Ensures user inputs for creating scraping jobs are checked on the client side before hitting the API.  
- **OpenAI (optional)**
  • Provides AI-driven analysis or enrichment on scraped data (e.g., summarization or sentiment).  

Together, these tools give us a fast, reliable, and attractive dashboard where users can sign in, kick off scraping tasks, and track their results in real time.

## 2. Backend Technologies

The backend handles user authentication, data storage, the scraping API, and background job processing.

- **Next.js API Routes**
  • Acts as our REST-style API under `app/api/scraping/`.  
  • Keeps frontend and backend code in one monorepo for easier development.  
- **TypeScript**
  • Adds static typing to JavaScript, reducing runtime errors and improving code clarity.  
- **Clerk**
  • A fully managed authentication service for sign-up, sign-in, and session management.  
  • Protects all `app/api/scraping/*` endpoints, ensuring only authenticated users can call them.  
- **Supabase (PostgreSQL)**
  • Provides a hosted PostgreSQL database with built-in Row Level Security (RLS).  
  • Stores our `ScrapeJob` and `ScrapeResult` tables securely, isolating each user’s data.  
- **Sequelize ORM**
  • Lets us define database models and migrations (`ScrapeJob`, `ScrapeResult`) in code.  
  • Simplifies queries and keeps schema changes organized.  
- **Joi**
  • Validates incoming API requests to ensure data is correctly shaped before business logic runs.  
  • Prevents malformed requests from causing errors downstream.  
- **Redis + BullMQ**
  • Introduces a queue system for long-running scraping tasks.  
  • Decouples scraping work from synchronous API calls so that jobs can be retried, scheduled, and scaled.  
- **WAHA API (or other scraping endpoints)**
  • An external service or custom connector used by our BullMQ worker to fetch data from target websites.  

These components work in harmony: API routes validate and authenticate requests, controllers use Sequelize to write job records, and a BullMQ worker picks up queued jobs to do the actual scraping and update results in the database.

## 3. Infrastructure and Deployment

A solid infrastructure ensures our app runs smoothly in production and can grow with demand.

- **Version Control: Git & GitHub**
  • Keeps track of code changes, supports pull requests, and enables collaborative development.  
- **CI/CD: GitHub Actions**
  • Automates linting, type-checking, and tests on every pull request.  
  • Automatically deploys to production when code is merged into the main branch.  
- **Hosting: Vercel**
  • Ideal for Next.js applications, offering zero-config deployments and global edge caching.  
  • Hosts both the frontend and API routes seamlessly.  
- **Redis Hosting (e.g., Upstash or Redis Cloud)**
  • A managed Redis service for reliable availability of our BullMQ queues.  
- **Environment Variables**
  • Stores all secrets (database URL, Clerk keys, Stripe keys, Redis URL) in a centralized `.env` file.  
  • Includes an `.env.example` template to guide new developers on required settings.  

These choices give us fast deployments, easy rollbacks, and the ability to add more worker instances or database replicas as traffic grows.

## 4. Third-Party Integrations

We rely on proven services to add essential features without reinventing the wheel.

- **Clerk** for user authentication and secure session handling.  
- **Supabase** for database hosting with built-in security policies.  
- **Stripe** for payment processing and subscription management.  
  • Uses metered billing based on a `tokens_consumed` metric from scraping jobs.  
  • Leverages webhooks to reconcile usage and automatically invoice customers.  
- **OpenAI** for optional AI-powered data enrichment on scraped content.  
- **Sentry** (recommended) for real-time error tracking in both API routes and background workers.  
- **WAHA API** or similar scraping endpoints to perform multi-platform data collection.  

By integrating these services, we focus on core business logic and trust experts to handle security, compliance, and uptime.

## 5. Security and Performance Considerations

Keeping user data safe and the UI responsive are top priorities.

Security measures:
- **Authentication & Authorization**: Clerk protects every API route.  
- **Row Level Security (RLS)**: Supabase ensures users only see their own scraping jobs and results.  
- **Input Validation**: Joi checks request payloads at the API boundary.  
- **Secrets Management**: Environment variables keep keys out of source code.  
- **Error Monitoring**: Sentry catches exceptions in real time, so we can fix issues quickly.  

Performance strategies:
- **Server-Side Rendering & Caching**: Next.js and Vercel reduce load times for dashboard pages.  
- **Data Fetching Caching**: React Query caches results and polls intelligently to avoid unnecessary network calls.  
- **Background Jobs**: Redis + BullMQ take heavy scraping off the main thread, keeping API responses fast.  
- **Code Splitting**: Next.js automatically splits code so users only download what they need.  

## 6. Conclusion and Overall Tech Stack Summary

Our technology choices strike a balance between developer productivity, user experience, and long-term scalability:

- **Next.js 14, React, Tailwind CSS, shadcn/ui** for a modern, fast, and maintainable frontend.  
- **Clerk, Supabase, Sequelize, Joi** for secure, reliable, and type-safe backend and data management.  
- **Redis + BullMQ** for robust background processing of scraping tasks.  
- **Stripe** for seamless, usage-based billing.  
- **OpenAI & Sentry** for optional AI enhancements and proactive error monitoring.  
- **GitHub Actions & Vercel** for continuous integration, delivery, and edge-optimized hosting.

This carefully curated stack leverages best-in-class tools so you can focus on building your multi-platform scraping logic and delivering value to your users, without getting bogged down by boilerplate or infrastructure complexity. Welcome to a solid foundation for your scraping engine journey!