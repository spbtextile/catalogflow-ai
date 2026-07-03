## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2026-07-03 - Disable Next.js Link prefetching in list views
**Learning:** In Next.js App Router, using `<Link>` components in long list views can cause scroll-triggered concurrent avalanches of heavy server-side database queries due to default prefetching behavior.
**Action:** Always use `prefetch={false}` on `<Link>` components within long list views to prevent performance bottlenecks, while leaving primary navigation untouched to preserve routing UX.
