# Frontend Guidelines for codeguide-multiplatform-scraper

This document outlines the frontend architecture, design principles, styling, component structure, state management, routing, performance optimizations, and testing strategies for the `codeguide-multiplatform-scraper` Next.js starter kit. It’s written in everyday language so that anyone—technical or not—can understand how the frontend is built and maintained.

## 1. Frontend Architecture

### 1.1 Overview
- **Framework:** Next.js 14 (App Router) provides file-based routing, server-side rendering (SSR), and API routes in one package.  
- **UI Library:** shadcn/ui (built on Radix) paired with Tailwind CSS for utility-first styling.  
- **Authentication:** Clerk handles signup, login, session management, and protecting API routes.  
- **Data Fetching & Caching:** TanStack React Query manages fetching, caching, and updating scraped-job data.  
- **Forms & Validation:** React Hook Form + Zod (or Joi on the server) ensures robust form handling.  
- **Payment UI:** Stripe.js and React Stripe components for secure card collection in the dashboard.  

### 1.2 Scalability, Maintainability & Performance
- **Modular Layouts & Folders:** Folder convention (`app/(dashboard)/`, `app/api/`, `components/`) keeps code organized by feature.  
- **Server Components & Client Components:** Leveraging Next.js’s distinction to reduce bundle size—render UI on the server when possible, hydrate interactive parts on the client.  
- **Utility-First CSS:** Tailwind ensures small, consistent styles and avoids unused CSS in production builds.  
- **Data-Driven UI:** React Query caching and background refetching keeps dashboards snappy and reduces redundant network calls.  

## 2. Design Principles

### 2.1 Key Principles
- **Usability:** Simple, familiar layouts—clear buttons, forms, and tables.  
- **Accessibility:** Semantic HTML, ARIA roles via Radix components, keyboard navigation, and color contrast checks.  
- **Responsiveness:** Mobile-first approach using Tailwind’s responsive utilities (e.g., `sm:`, `md:`, `lg:`).  
- **Consistency:** Shared design tokens (colors, spacing, typography) applied across all pages.  
- **Clarity:** Prioritize content (job tables, status badges) and hide complexity (background job processing) behind clear UI feedback.  

### 2.2 Applying the Principles
- **Forms:** Use accessible inputs with labels, error messages, and real-time validation feedback.  
- **Tables & Lists:** Striped rows, status badges, and loading skeletons guide users through job states.  
- **Navigation:** Sticky sidebar or top nav for quick access to “Create Job,” “My Jobs,” “Billing,” etc.

## 3. Styling and Theming

### 3.1 Styling Approach
- **Methodology:** Utility-first with **Tailwind CSS**.  
- **Component Styles:** styled via Tailwind classes in JSX or using `className` macros in shadcn/ui.  
- **Global Styles:** Minimal global CSS—mainly resets and font imports in `app/globals.css`.

### 3.2 Theming
- **Light/Dark Mode:** Tailwind’s `dark:` variant toggled via a top-level theme provider or localStorage.  
- **Design System:** shadcn/ui presets for buttons, inputs, modals—customized via Tailwind config tokens.

### 3.3 Visual Style
- **Overall Style:** Modern flat design with subtle glassmorphism accents on dashboard cards (semi-transparent backgrounds, soft blur).  
- **Color Palette:**
  • Primary: #4F46E5  
  • Secondary: #10B981  
  • Accent: #F59E0B  
  • Neutral Light: #F3F4F6  
  • Neutral Dark: #1F2937  
  • Error: #EF4444  
  • Success: #22C55E  

### 3.4 Typography
- **Font Family:** Inter (sans-serif) for a clean, modern look.  
- **Weights:** 400 (regular), 500 (medium), 700 (bold).  
- **Sizing:** Tailwind scale (`text-sm` → `text-xl`) ensures consistent hierarchy.

## 4. Component Structure

### 4.1 Organization
- `/app/(dashboard)/components/`: shared UI bits (job form, job table, status badges).  
- `/components/ui/`: generic primitives (buttons, modals, inputs from shadcn/ui).  
- `/scraping/`: domain logic (models, controllers, services) is kept out of UI and called by API routes.  

### 4.2 Reuse & Modularity
- **Atomic Components:** Buttons, inputs, badges live in `components/ui/` and are styled once.  
- **Feature Components:** JobCard, JobList, JobForm live in dashboard folder—compose atomic components for specific screens.  

### 4.3 Benefits of Component-Based Architecture
- **Maintainability:** Fix or update styles/logic in one place.  
- **Testability:** Each component can have its own unit tests.  
- **Scalability:** New features (e.g., AI enrichment panels) just add new components without modifying global styles.

## 5. State Management

### 5.1 Approach
- **Local UI State:** React’s `useState` or shadcn/ui hooks for modal open/close, form inputs.  
- **Server/Data State:** TanStack React Query for:  
  • Fetching job lists and details.  
  • Mutations for create, update, delete jobs.  
  • Automatic caching, retries, and optimistic updates.

### 5.2 Sharing State Across Components
- Queries and mutations are defined in a `services/api.ts` file. Components call hooks like `useJobsQuery()` and `useCreateJobMutation()`.  
- A global React Query provider wraps the app at the root, ensuring a shared cache and consistent refetch logic.

## 6. Routing and Navigation

### 6.1 Routing
- **Next.js App Router:** Files in `app/` map to pages.  
  • `app/dashboard/page.tsx` → `/dashboard`  
  • `app/dashboard/jobs/page.tsx` → `/dashboard/jobs`  
  • `app/dashboard/jobs/[id]/page.tsx` → `/dashboard/jobs/:id`  
  • `app/api/scraping/...` → API endpoints for job management.

### 6.2 Navigation Structure
- **Sidebar or Top Nav:** Links to Dashboard Overview, My Jobs, Create Job, Billing.  
- **Link Component:** Next.js `<Link>` for client-side transitions.  
- **Active States:** Highlight current section via Tailwind `bg-primary/10` or bold text.

## 7. Performance Optimization

### 7.1 Code Splitting & Lazy Loading
- **Dynamic Imports:** `next/dynamic` for heavy components (e.g., chart libraries) so users only download them when needed.  
- **Server Components:** Offload non-interactive UI to server, reducing JS on the client.

### 7.2 Asset Optimization
- **Images:** Next.js `<Image>` component auto-optimizes, lazy-loads, and serves modern formats (WebP).  
- **CSS:** Tailwind purge removes unused classes in production.  

### 7.3 Data Fetching Efficiency
- **React Query:** Batching, caching, and background refetching avoid redundant network calls.  
- **Stale-While-Revalidate:** Show fast cached UI then fetch fresh data.

## 8. Testing and Quality Assurance

### 8.1 Unit Tests
- **Jest** + **React Testing Library** for components.  
- Test UI elements, interactions (button clicks, form submissions), and snapshot testing for layout regressions.

### 8.2 Integration Tests
- **msw (Mock Service Worker):** Mock API responses from `/api/scraping` in tests.  
- Test forms + queries end-to-end within React Testing Library.

### 8.3 End-to-End Tests
- **Cypress** or **Playwright** for real-browser tests:  
  • User signup/login flows via Clerk.  
  • Create a scraping job, view status updates, download results.  

### 8.4 Continuous Integration
- Run lint (`ESLint`), type checks (TypeScript), unit & integration tests on every pull request.  
- Deploy previews via Vercel for visual QA before merging.

## 9. Conclusion and Overall Frontend Summary

This frontend stack balances developer productivity, performance, and scalability:
- **Next.js 14** powers routing, SSR, and API routes in one framework.  
- **Tailwind CSS + shadcn/ui** deliver a consistent, accessible design system.  
- **Clerk** secures access, **React Query** handles data, and **Stripe** integrates billing.  
- **Component-based architecture** and **clear folder conventions** make the code easy to navigate and extend.  
- **Testing at every layer** ensures reliability as features grow.

Together, these guidelines create a solid foundation for building, maintaining, and extending the multi-platform scraping engine in a user-friendly, performant, and secure way. 🎉
