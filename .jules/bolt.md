## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.
## 2024-05-23 - Link Prefetching in Next.js App Router Lists
**Learning:** Next.js aggressively prefetches `<Link>` components when they scroll into the viewport by default. In long lists, such as product catalogs, this can trigger dozens of concurrent server-side data fetches as the user scrolls, severely degrading performance.
**Action:** Always add `prefetch={false}` to `<Link>` components inside long list views to prevent scroll-triggered "prefetch avalanches". Prefetching will then only occur on hover, saving bandwidth and server load.
