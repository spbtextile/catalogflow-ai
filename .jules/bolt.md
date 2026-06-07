## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-06-07 - Next.js Link Prefetching in Long Lists
**Learning:** In Next.js App Router applications, `<Link>` components prefetch data by default when they enter the viewport. In long list views (like `/dashboard/products` or `/dashboard/image-studio`), scrolling can trigger a concurrent avalanche of heavy server-side database queries as many `<Link>` elements become visible simultaneously, causing severe performance degradation and latency spikes.
**Action:** Always use `prefetch={false}` on `<Link>` components within long list views to prevent these query avalanches. However, do not disable prefetching on primary navigation (like sidebars) as it degrades perceived client-side routing UX.
