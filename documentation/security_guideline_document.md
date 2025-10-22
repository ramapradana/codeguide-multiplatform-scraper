# Security Guidelines for `codeguide-multiplatform-scraper`

This document provides comprehensive security guidance tailored to the `codeguide-multiplatform-scraper` repository. It embeds security-by-design principles throughout the stack—Next.js, Clerk, Supabase, Stripe, Redis/BullMQ, and Sequelize—to ensure a robust, production-ready scraping engine.

## 1. Core Security Principles

- **Security by Design**: Integrate security at every layer—from API routes to background workers. Treat threats as part of the design process.
- **Least Privilege**: Grant minimal permissions to database roles, API keys, and Redis/BullMQ workers.
- **Defense in Depth**: Employ multiple overlapping controls (authentication, RLS, JWT checks, input validation, secure headers).
- **Fail Securely**: Catch and handle errors gracefully; never leak stack traces or sensitive internal details to clients.
- **Secure Defaults**: Ensure all environment variables, third-party integrations, and frameworks are locked down by default.

## 2. Authentication & Access Control

- **Clerk Integration**  
  - Protect every `/api/scraping/*` route with Clerk middleware.  
  - Use session timeouts and rotate tokens regularly.  
- **Role-Based Access Control**  
  - Define roles (`user`, `admin`) in Clerk or Supabase RLS.  
  - Enforce server-side checks in both Next.js routes and BullMQ workers.  
- **Session Security**  
  - Set cookies with `Secure`, `HttpOnly`, `SameSite=Strict`.  
  - Prevent session fixation by regenerating session IDs on login.

## 3. Input Handling & Output Encoding

- **Server-Side Validation**  
  - Use Joi schemas in each API route under `app/api/scraping/`.  
  - Return uniform error objects (avoid revealing validation logic).  
- **Prevent Injection**  
  - Use Sequelize parameterized queries; never interpolate raw SQL.  
  - Sanitize any direct string inputs before passing to external CLI tools or APIs.  
- **Strict Redirects**  
  - If redirecting users after job creation, validate against a hard-coded allowlist.

## 4. Data Protection & Privacy

- **Encryption In Transit**  
  - Enforce TLS 1.2+ on Next.js, Supabase, Redis, and external APIs (WAHA).  
- **Encryption At Rest**  
  - Ensure Supabase storage is encrypted.  
  - Secure Redis persistence with encryption if enabled.
- **Secret Management**  
  - Store API keys (Clerk, Stripe, WAHA) and database credentials in a secrets manager or environment variables; never commit `.env` to source control.  
- **PII Handling**  
  - Mask or redact any user PII in logs and error reports.  
  - Purge obsolete scrape results following a retention policy.

## 5. API & Service Security

- **HTTPS Only**  
  - Redirect all HTTP traffic to HTTPS via Next.js or hosting provider settings.  
- **Rate Limiting & Throttling**  
  - Apply per-user rate limits to `POST /api/scraping/jobs` using Next.js middleware or a proxy (e.g., Vercel edge functions).  
- **CORS Policy**  
  - Restrict origins to only the official frontend URLs.  
- **Versioned Endpoints**  
  - Prefix API routes with `/v1/` to support future changes safely.

## 6. Web Application Security Hygiene

- **CSRF Protection**  
  - Implement anti-CSRF tokens for any state-changing form actions not covered by Clerk (e.g., webhook handlers).  
- **Security Headers**  
  - `Content-Security-Policy`: Restrict scripts/styles to self and trusted CDNs.  
  - `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer-when-downgrade`.  
- **Cookie Attributes**  
  - Ensure `HttpOnly`, `Secure`, and appropriate `SameSite` flags are set.

## 7. Infrastructure & Configuration Management

- **Environment Configuration**  
  - Use a `.env.example` template; validate required env vars at startup.  
- **Server Hardening**  
  - Disable default/NTP/public ports; allow only necessary inbound (HTTPS, Redis) and outbound traffic.  
- **TLS Configuration**  
  - Use strong cipher suites; disable SSLv3/TLSv1.0/1.1.  
- **Disable Debug in Production**  
  - Ensure Next.js runs with `NODE_ENV=production`; remove detailed error pages.

## 8. Dependency Management

- **Lockfiles**  
  - Commit `package-lock.json` or `yarn.lock`.  
- **SCA Scanning**  
  - Integrate GitHub Dependabot or Snyk for CVE alerts.  
- **Minimize Footprint**  
  - Review and remove unused packages; prefer lightweight libraries.

## 9. Background Worker Security

- **BullMQ Workers**  
  - Run workers under a dedicated user with least privileges.  
  - Handle job failures: capture exceptions, update job status to `failed`, and push notifications to Sentry.  
  - Validate job payloads before processing.  
- **Redis Security**  
  - Enable AUTH with a strong password.  
  - Bind to private network interfaces; disable RESPOND `CONFIG` and dangerous commands if possible.

## 10. Monitoring, Logging & Incident Response

- **Centralized Logging**  
  - Ship logs from Next.js and workers to an external system (e.g., ELK, Datadog) with PII redaction.  
- **Error Tracking**  
  - Integrate Sentry in both API routes and worker processes.  
- **Alerting & SLAs**  
  - Define thresholds for job failure rates and API error rates; configure on-call alerts.
- **Incident Playbook**  
  - Document steps for key compromises (API key leak, DB breach, Redis takeover).

## 11. Next Steps & Recommendations

1. **Threat Modeling Workshop**: Engage stakeholders to identify high-risk scenarios around scraping failures, data leakage, and payment disputes.
2. **Implement RLS Policies**: Extend Supabase’s Row Level Security for `ScrapeJobs` & `ScrapeResults` tables to enforce per-user access.  
3. **Automated Testing**: Create unit tests for Joi schemas, integration tests for Next.js routes (mock Clerk/Redis), and end-to-end tests including Stripe webhooks.  
4. **CI/CD Security Gates**: Add lint/security scans (ESLint, npm audit, SCA) and require passing tests before merges.  
5. **Periodic Review**: Schedule quarterly dependency audits and quarterly review of env var secrets and access controls.

---

By following these guidelines, the `codeguide-multiplatform-scraper` project will establish a strong security foundation, safeguard user data, and deliver a resilient, scalable scraping service.