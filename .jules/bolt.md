## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-06-25 - Next.js Link Prefetching in List Views
**Learning:** In Next.js, `<Link>` components prefetch route data by default when they enter the viewport. In long list views (like data tables or product feeds) rendering hundreds of database-backed links, this creates an immediate avalanche of concurrent N+1 server-side queries on scroll, severely degrading both client CPU and server performance.
**Action:** Always add `prefetch={false}` to `<Link>` components rendered inside mapping loops for long list views to prevent scroll-triggered query avalanches.
