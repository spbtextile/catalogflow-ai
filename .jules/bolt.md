## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-06-17 - Disable Prefetching on Long Lists in Next.js App Router
**Learning:** In Next.js App Router, `<Link>` components prefetch their destination route data on hover/viewport entry by default. In long list views (like a list of products), this can trigger concurrent avalanches of heavy server-side database queries for each item in the list, degrading server performance and perceived loading time.
**Action:** Use `prefetch={false}` on `<Link>` components within long list views to prevent these unnecessary data fetches. Do not disable prefetching on primary navigation (like sidebars) as it degrades perceived client-side routing UX.
