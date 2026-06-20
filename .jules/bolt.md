## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.
## 2024-06-25 - Next.js Link prefetching causing concurrent avalanches
**Learning:** In Next.js App Router applications, long list views iterating over items with `<Link>` components trigger viewport prefetching by default. This can cause a massive spike in background network requests and server database queries, creating concurrent query avalanches that degrade both client and server performance.
**Action:** Use `prefetch={false}` on `<Link>` components within long lists (like product catalogs) to disable viewport prefetching while retaining hover prefetching, mitigating performance drops without sacrificing routing UX.
