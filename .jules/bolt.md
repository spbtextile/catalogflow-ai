## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-07-04 - Disable Link prefetching in long list views
**Learning:** By default, Next.js `<Link>` components prefetch route data when they enter the viewport. In long list views (like tables or feeds) that link to heavy server-rendered pages, scrolling down can trigger a concurrent avalanche of heavy database queries, severely degrading server performance.
**Action:** Always add `prefetch={false}` to `<Link>` components within long list views to prevent scroll-triggered concurrent avalanches of heavy server-side database queries. Do not disable prefetching on primary navigation (like sidebars).
