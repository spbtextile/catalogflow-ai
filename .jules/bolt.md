## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.
## 2024-07-08 - Disable Next.js Link Prefetching in Long Lists
**Learning:** By default, Next.js `<Link>` components prefetch their destination when they scroll into the viewport. In long lists (like products or images), this causes an "avalanche" of concurrent server requests and heavy database queries, severely degrading performance.
**Action:** Always add `prefetch={false}` to `<Link>` components rendered inside iterations (like `map` over arrays) for long lists to prevent scroll-triggered prefetching avalanches.
