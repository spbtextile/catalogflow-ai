## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.

## 2024-06-25 - Scroll-Triggered Database Avalanche with Next.js <Link>
**Learning:** Next.js prefetch feature is incredibly powerful, but in long list views, the automatic prefetching of `<Link>` components can trigger a wave of concurrent server-side database queries as the user scrolls, overloading the backend unnecessarily.
**Action:** Always disable prefetching (`prefetch={false}`) on `<Link>` components within list views displaying numerous items that individually require significant server-side data fetching. This ensures that the heavy operations only occur when the user explicitly clicks the link.