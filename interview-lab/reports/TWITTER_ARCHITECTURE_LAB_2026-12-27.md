# Twitter / X Full-Stack Architecture Lab — checkpoints 1–2

> Current status: see checkpoint 2 (§5 onward). Sections 1–4 preserve the historical checkpoint 1.

**Lab ID:** TWITTER-LAB-20261225  
**Checkpoint:** 2026-12-27, learner-confirmed pause  
**Event:** EVT-TWITTER-LAB-20261227-PAUSE-0001 (sequence 58)  
**Source:** snapshot 0.1.63, sequence 57; prior GIR evidence validation remains pending.  
**Classification:** POST_S04_SUPPLEMENTARY_GUIDED_STUDY_OUTSIDE_ANY_SPRINT  
**Status:** PAUSED_BY_LEARNER  
**Scope:** standalone guided architecture and code walkthroughs, started Dec 25; accumulated time confirmed Dec 27. No daily or per-block time split was supplied.

## 1. Time and progress

The learner initially requested a 360-minute Twitter/X deep dive, then explicitly doubled each block to a 720-minute budget. They now confirmed 180 minutes in total across all covered questions and requested a pause until tomorrow (Dec 28), resuming exactly at Browser Rendering Pipeline.

- Actual cumulative lab minutes: 180 (3h), of 720 planned (25% of time budget).
- Remaining planned budget: 540 minutes (9h); block-level time unknown.
- Previous historical confirmed minimum: 2605 minutes (43h25).
- New historical confirmed minimum: 2785 minutes (46h25). Wipro estimated time remains separate.
- Block 1 and Block 2 guided coverage complete; Block 3 partial through Guide Question 11 and section 3.42. Guide Question 12 was presented only; Browser Rendering Pipeline itself is NOT_STARTED.
- Blocks 4–10 not started as dedicated blocks. Several overlapping mechanisms were introduced in Block 1–3; avoid repeating explanations without a new scenario.
- Time completion is not content completion, delivery, independent competence, or readiness. No domain-minute allocation can be inferred.

| Block | Planned min | Status |
| --- | ---: | --- |
| 1 System Design & Requirements | 40 | COVERED |
| 2 Frontend Architecture | 90 | COVERED |
| 3 Frontend Performance & Real-Time | 90 | PARTIAL — resume at Guide Question 12 |
| 4 Backend Architecture & Security | 90 | NOT_STARTED as dedicated block |
| 5 PostgreSQL & Data Engineering | 90 | NOT_STARTED as dedicated block |
| 6 Timeline, Redis & Recommendations | 100 | NOT_STARTED as dedicated block |
| 7 Distributed Systems & Media | 80 | NOT_STARTED as dedicated block |
| 8 AWS, Docker & Kubernetes | 60 | NOT_STARTED as dedicated block |
| 9 CI/CD & Testing | 50 | NOT_STARTED as dedicated block |
| 10 Observability & Production Incidents | 30 | NOT_STARTED as dedicated block |

## 2. Covered topics (guided exposure)

### Block 1 — System Design (sections 1.1–1.93; Guide Questions 1–18)

Relevant registry IDs: ARCH-01, ARCH-02, BE-01, BE-02, BE-03, BE-05, BE-06, DB-01, DB-02, DB-03, DB-04, OPS-03, OPS-05.

- Functional/nonfunctional context, illustrative capacity estimates, read-heavy workloads, RPS, modular monolith versus traditional monolith/microservices/serverless, domain/data ownership, NestJS module exports, synchronous calls versus events, partial failure, latency, evolutionary architecture and workers.
- Stateless/stateful applications, per-process V8 memory, shared session storage in Redis, sticky sessions, horizontal/vertical scaling, database bottlenecks, connection pools, connection leak and finally, PgBouncer pooling modes, read replicas, WAL, replication lag.
- Read-your-own-writes, optimistic cache overlay, primary routing/TTL, replication position (LSN), synchronous replication, strong/eventual consistency and monotonic reads, operation-specific requirements and CAP trade-offs under network partition.
- SPOF, active-passive/active-active load balancing, VIP/VRRP, managed AWS ALB, Redis replication/Sentinel/Cluster/hash slots/quorum, PostgreSQL standby/promotion/failover, split brain, fencing, RTO/RPO, backups/PITR, Multi-AZ vs Multi-Region, capacity after AZ failure, autoscaling and graceful degradation.
- CDN/CloudFront edge and origin caching, public vs viewer-specific data and batch hydration, cache keys, Cache-Control directives, immutable versioned assets, invalidation/security, dynamic traffic routing and geographic latency.
- Regional/shard ownership, range/hash/geographic/directory-based sharding, consistent hashing and resharding, UUID/Snowflake identifiers and JavaScript precision, partitioning vs replication vs sharding, scatter-gather, parallel aggregation, partial responses, timeouts, tail latency.
- Materialized timeline/read models, fan-out on read/write/hybrid and celebrity problem, Redis sorted sets, hydration, deduplication, pipelining, hot keys, local/regional caches, request coalescing.
- Multi-level caching, cache-aside, local state vs rebuildable cache, LRU/LFU/TTL, Redis Pub/Sub vs BullMQ vs Kafka, stale cache repopulation, stale read races, delayed double-delete limitations, versioning, atomic commands/Lua, TTL jitter, singleflight Map/Promise/finally, distributed locks/lease/ownership token/atomic release, fencing.
- Redis outage cascading failure, circuit breaker, bulkhead, bounded queues/load shedding, stale-while-revalidate/stale-if-error, degraded operation, Redis resource isolation, eviction policies/logical DB limitations, RDB/AOF/persistence/replication/backup.

### Block 2 — Frontend Architecture (sections 2.1–2.119; Guide Questions 1–33)

Relevant registry IDs: FE-01, FE-02, FE-03, FE-04, FE-05, BE-02, BE-04, BE-05, DB-01, DB-02, ARCH-01, ARCH-02, OPS-02, QA-01.

- Modular frontend, FSD, Monorepo (Nx/Turborepo), route/build/runtime-based microfrontends, Module Federation hosts/remotes/shared React singleton, independent deployment trade-offs, CSS and contract isolation. Example Webpack integration; Next.js App Router/RSC compatibility left for verification.
- Shared-state ownership, browser Event Bus, CustomEvent/EventTarget, typed event contracts, subscribe/unsubscribe cleanup, BroadcastChannel/postMessage, versioned cache events, React Query updates, optimistic likes, request IDs, AbortController limits for mutations, idempotent REST verbs, serialized mutations and latest desired state, rollback races and derived optimistic overlays.
- Redux Toolkit createEntityAdapter, normalized entities and IDs, selectors, structural sharing/Immer, referential equality, React.memo/useCallback/useMemo, Context propagation and splitting, Zustand selectors/useShallow, high-level MobX comparison, heavy compute vs virtualization/transition, Web Workers/postMessage/lifecycle/request IDs and server-side ranking.
- Next.js SSR/SSG/ISR/CSR, client/server components, Streaming/Suspense, request waterfalls/parallel critical path, failure boundaries, BFF vs direct calls, GraphQL schema/resolvers/N+1, JOIN vs batching/DataLoader lifecycle and request-scoped authorization, NestJS provider scopes, depth/cost/pagination limits, persisted operations.
- Next.js cache layers and fetch options, per-user cache isolation and revocation risks (headers in fetch key), SSR hydration mismatch/localStorage/cookies, server component composition through children and eager server work, parallel/intercepting routes, TanStack Query initialData/staleTime/gcTime/prefetch/dehydrate/HydrationBoundary and server QueryClient isolation.
- TypeScript discriminated unions/narrowing/exhaustive never, runtime Zod schema inference and parsing, API forward/backward compatibility, unknown types and partial validation, versioning/feature flags/contract testing.
- Compound Components/Context/Object.assign, composition, headless Custom Hooks and accessibility concerns, Radix-style design system, portals vs DOM/React event tree, SyntheticEvent, capture/target/bubble, delegation, stopPropagation vs preventDefault, controlled/uncontrolled and controllable component state.
- React Hook Form refs/uncontrolled inputs/subscriptions/register/useWatch, Zod resolver, server mutations, debounced asynchronous username checks, AbortSignal, TOCTOU, database unique constraints/409, shared DTO schemas in monorepo, server authority/domain validation.

### Block 3 — Frontend Performance & Real-Time (sections 3.1–3.42; Guide Questions 1–11)

Relevant registry IDs: FE-01, FE-03, FE-05, BE-01, BE-04, BE-05, BE-06, DB-01, DB-02, ARCH-02.

- Offset vs cursor/keyset pagination, stable composite cursor/index, dynamic timelines, useInfiniteQuery; IntersectionObserver with Sentinel, root/rootMargin/threshold, prefetch and cleanup.
- List virtualization/TanStack Virtual, DOM vs JavaScript memory, overscan, dynamic heights and measurements, ResizeObserver, scroll anchoring, media dimensions/aspect-ratio and CLS; buffered new timeline entries, event handling by type.
- Polling, long polling, SSE, WebSocket; event stream IDs/reconnection, typing/status updates, distributed WebSocket instances, Redis Pub/Sub/Socket.IO Redis adapter, rooms, authentication, multi-device state, sticky sessions for polling transports.
- Missed events, event replay/delta synchronization, sequence/cursor, duplicate/gap handling, delivery acknowledgements, exponential backoff+jitter, idempotency key and retry, PostgreSQL unique constraint and upsert caveats.
- Heartbeat/Ping/Pong, stale connections, Redis TTL presence per connection, inbound WebSocket backpressure, bounded buffering, batching, coalescing absolute values vs preserving messages, flow control, replay and worker offload.

## 3. Guided observations and remaining gaps

Learner demonstrated useful reasoning in modular-monolith selection for a small team, process-local session isolation, DB bottleneck and pool/replica options, operation-specific consistency, SPOF detection, global CDN/static resources, BFF trade-off and GraphQL N+1 count, discriminated unions, runtime validation and backend authority, stopPropagation, IntersectionObserver, virtualization vs memory, SSE vs WebSocket for major flows.

Partial or explanation-dependent areas: replica read-after-write and AZ placement details; geographic sharding/cross-shard aggregation and fan-out; cache invalidation/coalescing/locks/Redis failures and isolation; microfrontend state ownership and ordered mutations; selector/referential equality, Context subscriptions and heavy computation; Next.js RSC execution/caching/parallel data fetching and QueryClient isolation; DataLoader scope/authorization and query complexity; controlled/uncontrolled components and RHF; cursor pagination/layout shift; distributed WebSocket delivery/replay/idempotency/heartbeat/backpressure. Most later real-time scenarios received '?' (explanation requested). These are guided observations, not scores or newly verified gaps at L-level. No promotion or mastery claim.

Historical blockers, correction counts, eligibility restrictions (including GIR retention-only roots and historical implementation gates) and S01–S04 acceptance remain unchanged. Conceptual examples and teacher-provided solutions are not runtime evidence. No independent review, code execution, application change, cloud deployment, or new sprint. Historical GIR H04/H05 handoffs remain pending. Public historical Twitter/xAI recommendation code and PWA material were consulted at planning; teaching examples primarily describe a hypothetical Twitter-like system in the learner's stack, not verified claims about current X production architecture. Primary vendor docs were selectively checked (AWS and Next.js); other examples remain illustrative.

## 4. Exact resume point

**Dec 28, on learner instruction:** Block 3, Guide Question 12 — Browser Rendering Pipeline. Status NOT_STARTED; prompt was presented but not answered or explained. Start here, without repeating earlier questions.

Compare CSS `left: 100px`, `transform: translateX(100px)`, and `width: 500px`; explain Style → Layout/Reflow → Paint → Composite, why transform/opacity often permit compositor-only animation, conditions and exceptions, layout thrashing and practical measurement. Then continue remaining Block 3 topics (browser performance, memory, multi-tab/real-time as needed, browser security and testing) and dedicated Blocks 4–10; avoid duplicated coverage and preserve historical gates.

No actual time for later work recorded. S05 remains NOT_AUTHORIZED.

## 5. Checkpoint 2 — 2026-12-28

**Event:** EVT-TWITTER-LAB-20261228-PAUSE-0001 (sequence 59)  
**Source:** snapshot 0.1.64, sequence 58  
**Status:** PAUSED_BY_LEARNER  
**Classification:** POST_S04_SUPPLEMENTARY_GUIDED_STUDY_OUTSIDE_ANY_SPRINT

Learner resumed at Browser Rendering Pipeline and explicitly confirmed another 60 minutes at this checkpoint. The date/domain/block split of the continuation is unknown.

- Additional confirmed time: 60 minutes.
- Cumulative lab time: 240/720 minutes (4h of 12h; 33.3% of time budget).
- Remaining planned time: 480 minutes (8h).
- Historical confirmed minimum: 2845 minutes (47h25); Wipro estimate remains separate.
- Blocks 1–2 previously covered; further browser-performance, security and offline topics covered; subsequent questions explored overlapping topics from backend reliability, PostgreSQL, Redis and Timeline (Blocks 4–7). No full additional dedicated block completion inferred. Dedicated cloud, CI/CD, testing and observability follow-up remains.
- Q15 Event Loop explicitly skipped by learner ("next - I know it"); no independent assessment.
- Q41 Transactional Outbox presented only, NOT_STARTED.

## 6. Topics covered since checkpoint 1 (guided exposure)

| Guide question | Covered topics |
| --- | --- |
| 12–14 | Browser rendering Style, Layout/Reflow, Paint, Composite; transform/opacity vs geometry changes; frame budget; forced synchronous layout, layout thrashing, read/write batching, requestAnimationFrame; React useEffect vs useLayoutEffect and dropdown measurement. |
| 15 | Event Loop skipped on learner instruction; no new evidence. |
| 16–18 | JS/browser memory leaks, listener identity and cleanup, heap snapshots/retainers; shallow/deep copying and structural sharing; browser storage (cookies, IndexedDB and local storage). |
| 19–21 | Cookie security (HttpOnly, Secure, SameSite), XSS/CSRF, same-origin vs same-site, CORS/preflight/credentials; CSP directives, nonce/hash and clickjacking protection. |
| 22 | Core Web Vitals LCP/INP/CLS, TTFB, FCP, TBT, FID distinction, FPS; main-thread vs server latency, layout stability, production measurement and DevTools. |
| 23–24 | Service Worker vs Web Worker; lifecycle, fetch interception, Cache First/Network First/SWR/Network Only, offline outbox in IndexedDB and Background Sync limitations; stable idempotency key and unique constraint, repeated POST, race condition and HTTP idempotence. |
| 25–28 | Retry Storm, exponential backoff and jitter, bounded retries/Retry-After; Circuit Breaker CLOSED/OPEN/HALF_OPEN, fallback and graceful degradation; Bulkhead, isolated connection pools and workers, bounded concurrency; rate limiting, load shedding, backpressure and autoscaling. |
| 29–30 | Fixed Window, Sliding Window Log/Counter, Token Bucket, Leaky Bucket and burst traffic; distributed rate limiting with Redis, GET/INCR race, atomic increment and expiration, Lua/EVAL, Pipeline vs MULTI/EXEC vs WATCH; no rollback guarantee. |
| 31 | Distributed locks: SET NX EX, lease expiry, unique ownership token and compare-and-delete, renewal/watchdog, fencing tokens validated at resource, Redlock quorum and limits. |
| 32–34 | Lost Update, atomic SQL update/Prisma increment, pessimistic SELECT FOR UPDATE, optimistic version checking/409; ACID, dirty/non-repeatable/phantom reads, PostgreSQL isolation and MVCC snapshots, VACUUM/AUTOVACUUM, dead tuples/table bloat, long-running transactions, ANALYZE. |
| 35–36 | PostgreSQL query planner, B-Tree/composite/covering/partial indexes, sequential/index/index-only/bitmap heap scans, EXPLAIN vs EXPLAIN ANALYZE BUFFERS, selectivity and write cost, leftmost prefix, equality/range conditions, other index types. |
| 37 | Offset vs keyset pagination, concurrent inserts/deletes, stable composite cursor, opaque cursor, SQL index and TanStack useInfiniteQuery/IntersectionObserver/virtualization. |
| 38–39 | Partitioning vs sharding, partition pruning, range/list/hash strategies, shard key trade-offs, scatter-gather, modulo remapping vs consistent hash ring, virtual nodes, Redis Cluster hash slots distinction. |
| 40 | Fan-out on Read/Write, materialized read model, write amplification, celebrity problem, hybrid fan-out, BullMQ workers, Redis ZSET timeline, bounded timeline size, merge/ranking/deduplication/authorization. |

All above are guided conceptual exposure and revisits of some previously introduced topics. Most answers were supplied by the guide following learner requests for explanation; no numeric score, independent competence, runtime execution or delivery evidence is claimed. Historical blocker/correction limits and eligibility remain unchanged (including prior DB-03/DB-04 and BE-07 restrictions; conceptual exposure does not reopen or clear them). MDN and web.dev documentation selectively checked for CSP and Core Web Vitals; other examples illustrative, not executed or verified against current X production architecture. No code changes, deployments or new sprint.

## 7. Exact next action

Resume only on learner instruction at **Guide Question 41 — Transactional Outbox / Dual Write Problem**, presented but not yet explained: PostgreSQL saves a tweet, then NestJS crashes before adding the BullMQ fan-out job. Discuss atomic persistence of tweet + outbox event, relay, retries/idempotent consumers, CDC/Debezium and failure boundaries. Continue remaining backend/distributed systems, media, cloud, CI/CD, security and testing/observability topics without unnecessary repeats.

S04 remains CLOSED; S05 NOT_AUTHORIZED. Canonical competency registry unchanged; GIR-20261224-H04 and H05 remain pending manual transfer. 
