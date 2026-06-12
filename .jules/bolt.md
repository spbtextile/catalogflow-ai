## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-10-24 - Prevent Scroll-Triggered Prefetch Avalanches
**Learning:** Next.js `<Link>` components prefetch data when they enter the viewport. In pages with long lists (like products or dashboards), scrolling quickly can trigger a massive avalanche of concurrent server requests, overloading the database and degrading perceived frontend performance.
**Action:** Always add `prefetch={false}` to `<Link>` components rendered inside lists or tables. Do not disable it on primary navigation (like sidebars) to maintain fast client-side routing.
