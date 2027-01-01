# Daily Log

## 2026-09-11
Webhooks from payment providers (Stripe, PayPal) should be idempotent — a retry should never double-charge or double-fulfill.

## 2026-09-12
Pagination with cursor-based keys scales far better than OFFSET once a table gets into the millions of rows.

## 2026-09-13
CSS container queries are production-ready now and often replace what used to need a JS resize observer.

## 2026-09-14
Idempotency keys on POST endpoints prevent duplicate submissions from flaky mobile networks and double-clicks alike.

## 2026-09-15
Webhooks from payment providers (Stripe, PayPal) should be idempotent — a retry should never double-charge or double-fulfill.

## 2026-09-16
Log structured JSON, not free-text strings — it's the difference between grepping and actually querying your logs later.

## 2026-09-17
Zod schemas can double as both API validation and TypeScript types — one source of truth beats writing both by hand.

## 2026-09-18
React's key prop should be a stable ID, never an array index, if the list can reorder or filter.

## 2026-09-19
CSS container queries are production-ready now and often replace what used to need a JS resize observer.

## 2026-09-20
Optimistic UI updates feel instant, but always reconcile with the server response — don't just trust the optimistic state forever.

## 2026-09-21
A loading skeleton that matches the real layout feels faster than a spinner, even at the same actual load time.

## 2026-09-22
Webhooks from payment providers (Stripe, PayPal) should be idempotent — a retry should never double-charge or double-fulfill.

## 2026-09-23
Pagination with cursor-based keys scales far better than OFFSET once a table gets into the millions of rows.

## 2026-09-24
Edge functions are great for latency-sensitive reads, but keep anything with side effects on a normal server you can retry safely.

## 2026-09-25
Testing the unhappy path (network failure, empty state, permission denied) catches more real bugs than testing the happy path twice.

## 2026-09-26
Log structured JSON, not free-text strings — it's the difference between grepping and actually querying your logs later.

## 2026-09-27
CSS container queries are production-ready now and often replace what used to need a JS resize observer.

## 2026-09-28
JWT expiry is a UX decision as much as a security one — too short and you annoy users with constant re-logins.

## 2026-09-29
A composite index only helps a query if the leading column is used in the WHERE clause — column order matters.

## 2026-09-30
Client-side form validation is UX, not security — validate again on the server no matter how good the frontend checks are.

## 2026-10-01
Log structured JSON, not free-text strings — it's the difference between grepping and actually querying your logs later.

## 2026-10-02
A staging environment that doesn't mirror production data volume will hide the bugs that only show up at scale.

## 2026-10-03
Optimistic UI updates feel instant, but always reconcile with the server response — don't just trust the optimistic state forever.

## 2026-10-04
Edge functions are great for latency-sensitive reads, but keep anything with side effects on a normal server you can retry safely.

## 2026-10-05
Zod schemas can double as both API validation and TypeScript types — one source of truth beats writing both by hand.

## 2026-10-06
Log structured JSON, not free-text strings — it's the difference between grepping and actually querying your logs later.

## 2026-10-07
Log structured JSON, not free-text strings — it's the difference between grepping and actually querying your logs later.

## 2026-10-08
A staging environment that doesn't mirror production data volume will hide the bugs that only show up at scale.

## 2026-10-09
Testing the unhappy path (network failure, empty state, permission denied) catches more real bugs than testing the happy path twice.

## 2026-10-10
CORS errors almost always mean the preflight OPTIONS request isn't being handled, not that the actual request is wrong.

## 2026-10-11
Log structured JSON, not free-text strings — it's the difference between grepping and actually querying your logs later.

## 2026-10-12
CSS container queries are production-ready now and often replace what used to need a JS resize observer.

## 2026-10-13
Log structured JSON, not free-text strings — it's the difference between grepping and actually querying your logs later.

## 2026-10-14
Idempotency keys on POST endpoints prevent duplicate submissions from flaky mobile networks and double-clicks alike.

## 2026-10-15
A staging environment that doesn't mirror production data volume will hide the bugs that only show up at scale.

## 2026-10-16
Rate-limit your own public API endpoints before someone else finds out you didn't.

## 2026-10-17
A well-named git commit is documentation you write once and read forever — future-you will thank present-you.

## 2026-10-18
Idempotency keys on POST endpoints prevent duplicate submissions from flaky mobile networks and double-clicks alike.

## 2026-10-19
TypeScript's strict mode catches a surprising number of real bugs, not just style nits — worth the initial pain of turning it on.

## 2026-10-20
A well-named git commit is documentation you write once and read forever — future-you will thank present-you.

## 2026-10-21
Testing the unhappy path (network failure, empty state, permission denied) catches more real bugs than testing the happy path twice.

## 2026-10-22
A loading skeleton that matches the real layout feels faster than a spinner, even at the same actual load time.

## 2026-10-23
CORS errors almost always mean the preflight OPTIONS request isn't being handled, not that the actual request is wrong.

## 2026-10-24
Optimistic UI updates feel instant, but always reconcile with the server response — don't just trust the optimistic state forever.

## 2026-10-25
Postgres partial indexes (CREATE INDEX ... WHERE ...) can shrink index size a lot when you only ever query a subset of rows.

## 2026-10-26
Pagination with cursor-based keys scales far better than OFFSET once a table gets into the millions of rows.

## 2026-10-27
Optimistic UI updates feel instant, but always reconcile with the server response — don't just trust the optimistic state forever.

## 2026-10-28
useMemo and useCallback aren't free — only reach for them when a child is memoized or a computation is genuinely expensive.

## 2026-10-29
Supabase Realtime subscriptions can pile up fast if components don't clean up on unmount — always return the unsubscribe function.

## 2026-10-30
Node's structuredClone() is a built-in deep clone — no need for JSON.parse(JSON.stringify()) anymore.

## 2026-10-31
Node's structuredClone() is a built-in deep clone — no need for JSON.parse(JSON.stringify()) anymore.

## 2026-11-01
CSS container queries are production-ready now and often replace what used to need a JS resize observer.

## 2026-11-02
Log structured JSON, not free-text strings — it's the difference between grepping and actually querying your logs later.

## 2026-11-03
React's key prop should be a stable ID, never an array index, if the list can reorder or filter.

## 2026-11-04
Multi-tenant SaaS: always scope queries by tenant_id at the query-builder level, not just in RLS, so a bug fails loudly instead of leaking data.

## 2026-11-05
Optimistic UI updates feel instant, but always reconcile with the server response — don't just trust the optimistic state forever.

## 2026-11-06
TypeScript's strict mode catches a surprising number of real bugs, not just style nits — worth the initial pain of turning it on.

## 2026-11-07
A good onboarding flow saves support tickets — the cheapest customer support is the one you never need.

## 2026-11-08
Debounce expensive onChange handlers in React forms — it cuts re-renders and API calls dramatically on large forms.

## 2026-11-10
A monorepo with shared types between frontend and backend kills a whole category of "the API changed and nobody told the client" bugs.

## 2026-11-10
Database migrations should always be reversible — write the down migration before you need it in a panic.

## 2026-11-11
Optimistic UI updates feel instant, but always reconcile with the server response — don't just trust the optimistic state forever.

## 2026-11-12
Postgres EXPLAIN ANALYZE is the fastest way to find out why a "simple" query is suddenly slow after the table grew.

## 2026-11-13
Environment-specific config belongs in env vars, never hardcoded — even "just for now" hardcoding has a way of becoming permanent.

## 2026-11-14
A loading skeleton that matches the real layout feels faster than a spinner, even at the same actual load time.

## 2026-11-15
A staging environment that doesn't mirror production data volume will hide the bugs that only show up at scale.

## 2026-11-17
Postgres partial indexes (CREATE INDEX ... WHERE ...) can shrink index size a lot when you only ever query a subset of rows.

## 2026-11-17
A composite index only helps a query if the leading column is used in the WHERE clause — column order matters.

## 2026-11-18
Multi-tenant SaaS: always scope queries by tenant_id at the query-builder level, not just in RLS, so a bug fails loudly instead of leaking data.

## 2026-11-19
Database migrations should always be reversible — write the down migration before you need it in a panic.

## 2026-11-20
A loading skeleton that matches the real layout feels faster than a spinner, even at the same actual load time.

## 2026-11-21
CSS container queries are production-ready now and often replace what used to need a JS resize observer.

## 2026-11-22
Client-side form validation is UX, not security — validate again on the server no matter how good the frontend checks are.

## 2026-11-24
Supabase Row Level Security policies are evaluated per-row — write them with an index-friendly WHERE clause or they'll silently slow every query.

## 2026-11-25
Next.js server actions still need their own input validation — never trust the client just because the call looks server-side.

## 2026-11-26
A staging environment that doesn't mirror production data volume will hide the bugs that only show up at scale.

## 2026-11-27
Idempotency keys on POST endpoints prevent duplicate submissions from flaky mobile networks and double-clicks alike.

## 2026-11-28
Postgres partial indexes (CREATE INDEX ... WHERE ...) can shrink index size a lot when you only ever query a subset of rows.

## 2026-11-28
console.log debugging is fine right up until production — then it's a silent perf and log-noise cost.

## 2026-11-29
A composite index only helps a query if the leading column is used in the WHERE clause — column order matters.

## 2026-12-01
TypeScript's strict mode catches a surprising number of real bugs, not just style nits — worth the initial pain of turning it on.

## 2026-12-02
A loading skeleton that matches the real layout feels faster than a spinner, even at the same actual load time.

## 2026-12-03
Testing the unhappy path (network failure, empty state, permission denied) catches more real bugs than testing the happy path twice.

## 2026-12-04
Next.js server actions still need their own input validation — never trust the client just because the call looks server-side.

## 2026-12-05
A composite index only helps a query if the leading column is used in the WHERE clause — column order matters.

## 2026-12-06
Log structured JSON, not free-text strings — it's the difference between grepping and actually querying your logs later.

## 2026-12-08
Vercel's edge config and ISR revalidation are a cheap way to get near-static performance on data that changes a few times a day.

## 2026-12-09
React's key prop should be a stable ID, never an array index, if the list can reorder or filter.

## 2026-12-10
Edge functions are great for latency-sensitive reads, but keep anything with side effects on a normal server you can retry safely.

## 2026-12-11
Node's structuredClone() is a built-in deep clone — no need for JSON.parse(JSON.stringify()) anymore.

## 2026-12-12
React Query's staleTime vs cacheTime confusion is the #1 cause of "why is this refetching so much" bugs.

## 2026-12-13
Multi-tenant SaaS: always scope queries by tenant_id at the query-builder level, not just in RLS, so a bug fails loudly instead of leaking data.

## 2026-12-14
Cache invalidation is still one of the two hard problems in computer science — design the invalidation strategy before you cache anything.

## 2026-12-15
Long-running Node processes should always have a health check endpoint — you can't fix what you can't see is broken.

## 2026-12-16
Node's structuredClone() is a built-in deep clone — no need for JSON.parse(JSON.stringify()) anymore.

## 2026-12-16
console.log debugging is fine right up until production — then it's a silent perf and log-noise cost.

## 2026-12-17
Cache invalidation is still one of the two hard problems in computer science — design the invalidation strategy before you cache anything.

## 2026-12-18
Cache invalidation is still one of the two hard problems in computer science — design the invalidation strategy before you cache anything.

## 2026-12-19
useMemo and useCallback aren't free — only reach for them when a child is memoized or a computation is genuinely expensive.

## 2026-12-20
A composite index only helps a query if the leading column is used in the WHERE clause — column order matters.

## 2026-12-21
Log structured JSON, not free-text strings — it's the difference between grepping and actually querying your logs later.

## 2026-12-22
Postgres partial indexes (CREATE INDEX ... WHERE ...) can shrink index size a lot when you only ever query a subset of rows.

## 2026-12-23
A good onboarding flow saves support tickets — the cheapest customer support is the one you never need.

## 2026-12-24
Zod schemas can double as both API validation and TypeScript types — one source of truth beats writing both by hand.

## 2026-12-25
Supabase Realtime subscriptions can pile up fast if components don't clean up on unmount — always return the unsubscribe function.

## 2026-12-26
Supabase Row Level Security policies are evaluated per-row — write them with an index-friendly WHERE clause or they'll silently slow every query.

## 2026-12-27
Edge functions are great for latency-sensitive reads, but keep anything with side effects on a normal server you can retry safely.

## 2026-12-29
Supabase Row Level Security policies are evaluated per-row — write them with an index-friendly WHERE clause or they'll silently slow every query.

## 2026-12-29
Batch your database writes where you can — N+1 writes are just as costly as N+1 reads.

## 2026-12-30
Testing the unhappy path (network failure, empty state, permission denied) catches more real bugs than testing the happy path twice.

## 2026-12-31
Webhooks from payment providers (Stripe, PayPal) should be idempotent — a retry should never double-charge or double-fulfill.

## 2027-01-01
Edge functions are great for latency-sensitive reads, but keep anything with side effects on a normal server you can retry safely.
