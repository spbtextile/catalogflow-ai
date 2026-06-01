## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-05-23 - Prevent Next.js Link prefetching concurrent query avalanches
**Learning:** In Next.js App Router applications, `<Link>` components automatically prefetch data when they enter the viewport. In navigation sidebars or long list views, scrolling can trigger a massive concurrent avalanche of heavy server-side database queries as multiple links are prefetched simultaneously, degrading performance.
**Action:** Always use `prefetch={false}` on `<Link>` components within navigation sidebars or long list views to prevent this aggressive scroll-triggered prefetching behavior.
