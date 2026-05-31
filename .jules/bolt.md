## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.
## 2024-05-23 - Link Prefetching in Next.js
**Learning:** In Next.js, `<Link>` components automatically prefetch route payloads when they enter the viewport. In pages with long lists (like products) or in persistent navigation components (like sidebars), this can trigger a massive number of concurrent server-side database queries, causing significant performance degradation and N+1 query-like symptoms.
**Action:** Always add `prefetch={false}` to `<Link>` components that appear in long lists, tables, or complex navigation sidebars to defer prefetching until the user hovers over the link, saving bandwidth and server resources.
