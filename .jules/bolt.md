## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-05-24 - Disable Link prefetching in long list views
**Learning:** Next.js `<Link>` components automatically prefetch data when they enter the viewport. In long lists, this can cause a concurrent avalanche of server-side database queries as the user scrolls, degrading perceived client-side performance and increasing server load.
**Action:** Use `prefetch={false}` on `<Link>` components within long list views to prevent these scroll-triggered avalanches. Do not disable prefetching on primary navigation (like sidebars) as it degrades perceived client-side routing UX.
