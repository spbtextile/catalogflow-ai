## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.
## 2024-05-24 - Disable Link prefetching in Next.js App Router for long lists
**Learning:** Next.js `<Link>` components prefetch data by default when visible in the viewport. In long list views connected to heavy server-side database queries, scrolling can trigger a concurrent avalanche of prefetch requests, leading to database connection exhaustion and blocked main threads.
**Action:** Add `prefetch={false}` to `<Link>` tags within long lists or grids (like product lists) to prevent scroll-triggered query cascades, while keeping prefetching on primary navigation like sidebars.
