## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.
## 2024-07-01 - Disable Link Prefetching on Long Lists
**Learning:** Next.js pre-fetches `<Link>` components by default when they enter the viewport. In long lists like product tables or generated image feeds, this can lead to dozens of simultaneous server-side data fetching avalanches as the user scrolls, unnecessarily blocking the main thread and spiking backend load.
**Action:** Always add `prefetch={false}` to `<Link>` components that render dynamically inside large lists or loops (e.g., product feeds, transaction history). Note that Next.js still fetches the route in the background on hover when this is set.
