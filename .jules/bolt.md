## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-06-13 - Next.js Link Prefetching in Long Lists
**Learning:** In Next.js App Router, `<Link>` components prefetch their destination route data by default when they enter the viewport. In long lists (like product catalogs or image studios), fast scrolling can trigger dozens of concurrent database queries on the server to prefetch pages the user might never click, causing severe performance degradation and "query avalanches".
**Action:** Use `prefetch={false}` on `<Link>` components within long list views. Do not disable prefetching on primary navigation (like sidebars) as it degrades perceived client-side routing UX.
