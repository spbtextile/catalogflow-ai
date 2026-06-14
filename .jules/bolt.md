## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-05-23 - Prevent Concurrent Avalanches of DB Queries in Next.js Link Pre-fetching
**Learning:** Next.js `<Link>` components aggressively prefetch route data automatically when they scroll into the viewport. In lists linking to heavy pages (e.g., product detail pages that trigger db queries), this can cause dozens of simultaneous background network requests.
**Action:** Use `prefetch={false}` on `<Link>` elements inside long list and table views to prevent unintentional scroll-triggered server load and database congestion.
