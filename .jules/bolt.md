## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2026-06-09 - Next.js Link Prefetching on Long Lists
**Learning:** In Next.js App Router, `<Link>` components prefetch data for linked pages by default when they enter the viewport. In long lists, this can cause a "concurrent avalanche" of heavy server-side database queries as users scroll, dragging down performance and potentially rate-limiting the database.
**Action:** Use `prefetch={false}` on `<Link>` components within long list views to prevent these unnecessary queries. Do not disable prefetching on primary navigation (like sidebars) as it degrades perceived client-side routing UX.
