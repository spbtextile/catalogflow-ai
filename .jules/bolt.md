## 2024-05-23 - React Cache for Next.js App Router Database Calls
**Learning:** In Next.js App Router, functions like `getCurrentUser()` can be called multiple times across a single request (e.g., in a layout, a page, and nested server components). This causes redundant N+1 queries to the database if not properly cached.
**Action:** Always wrap custom data-fetching functions (like Prisma queries) with `React.cache()` to memoize their execution for the duration of a server request, preventing redundant executions and improving latency significantly.
## 2026-06-23 - Next.js Link Prefetching in Lists
**Learning:** In Next.js App Router, placing Next.js Link components in long lists without prefetch set to false triggers an avalanche of concurrent server-side data fetching requests when the user scrolls, overloading the database and blocking critical client-side network requests.
**Action:** Always add prefetch set to false to Link components rendered inside mapping functions or long scrolling list views. Leave default prefetching on for static UI like navigation sidebars.
