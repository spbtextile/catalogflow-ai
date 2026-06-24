## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-06-24 - Disable Link Prefetching in Next.js Long Lists
**Learning:** By default, Next.js `<Link>` components prefetch data when they enter the viewport. In a long list of dynamically rendered items (like product grids), this default behavior can cause massive concurrent spikes of database queries and server overload during user scrolling.
**Action:** Always add `prefetch={false}` to Next.js `<Link>` components rendered within mapping loops of long lists. Only omit this optimization on primary navigation menus where perceived click latency is more important than server load.
