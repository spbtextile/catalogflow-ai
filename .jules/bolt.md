## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.
## 2024-05-23 - Link Prefetching in Long Lists
**Learning:** By default, Next.js `<Link>` components prefetch data when they enter the viewport. In a long list or table of products, scrolling can trigger dozens or hundreds of concurrent prefetch requests, hammering the server and database for pages the user may never visit.
**Action:** Always set `prefetch={false}` on `<Link>` components within long list views to prevent concurrent avalanches of heavy server-side database queries on scroll.
