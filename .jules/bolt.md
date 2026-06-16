## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.
## 2024-05-24 - Disable prefetching on long lists
**Learning:** In Next.js App Router, `<Link>` components by default prefetch data as soon as they enter the viewport. If placed inside a long list component (e.g. products map), this causes an avalanche of concurrent network requests that degrades browser and server performance.
**Action:** Use `prefetch={false}` on `<Link>` components rendered inside maps that represent long list views to prevent prefetch cascades. Do not disable prefetching on main layout components (like sidebars).
