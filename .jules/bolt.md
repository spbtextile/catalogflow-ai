## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-06-29 - Prevent Concurrent DB Query Avalanches in Next.js Long Lists
**Learning:** In Next.js App Router applications, the `<Link>` component prefetches route data by default as soon as the link enters the viewport. When dealing with long lists of items, this can cause a massive avalanche of concurrent server-side database queries as the user scrolls, degrading performance.
**Action:** Always use `prefetch={false}` on `<Link>` components within long list views (like tables or product lists) to prevent scroll-triggered concurrent avalanches of heavy server-side database queries. Do not disable prefetching on primary navigation (like sidebars) as it degrades perceived client-side routing UX.
