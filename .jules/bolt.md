## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-05-23 - Disable Link Prefetching in Long Lists
**Learning:** In Next.js App Router applications, the `<Link>` component defaults to `prefetch={true}`, meaning that anytime a link enters the viewport, it fetches the React Server Component payload for that route in the background. In long lists (like product tables), scrolling down can trigger a concurrent avalanche of heavy server-side database queries, causing performance bottlenecks and high latency.
**Action:** Use `prefetch={false}` on `<Link>` components within long list views to prevent scroll-triggered concurrent avalanches of heavy server-side database queries. Do not disable prefetching on primary navigation (like sidebars) as it degrades perceived client-side routing UX.
