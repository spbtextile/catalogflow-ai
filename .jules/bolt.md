## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.
## 2024-05-24 - Disable Link prefetching in long lists
**Learning:** In Next.js App Router applications, rendering long lists of prefetch-enabled `<Link>` components can trigger a concurrent avalanche of heavy server-side database queries as the user scrolls, severely degrading performance.
**Action:** Use `prefetch={false}` on `<Link>` components within long list views to prevent these unnecessary prefetching calls, while leaving them enabled on primary navigation elements (like sidebars).
