## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-06-19 - Disable Prefetching on Long List Views
**Learning:** Next.js App Router defaults to aggressively prefetching `<Link>` components as they scroll into the viewport. In pages with long lists of items, this can cause a concurrent avalanche of prefetch requests, putting severe and unnecessary load on the server for heavy server-rendered pages (e.g., executing multiple complex database queries in parallel).
**Action:** Use `prefetch={false}` on `<Link>` components within long list or table views. Do NOT disable prefetching on primary navigation elements (like sidebars or main menus) as that will degrade the perceived performance of client-side routing. Keep it enabled where navigation is highly probable.
