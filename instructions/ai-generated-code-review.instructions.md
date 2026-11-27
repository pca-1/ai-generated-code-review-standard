---
description: 'Core full-risk review baseline for AI-generated code: 12 categories, fixed review order, risk levels and merge gate. Platform-specific rules live in frontend/ and mobile/ instructions.'
applyTo: '**'
---

# AI-Generated Code Review - Core

Treat every AI-produced diff as a proposal from someone who has never seen this repository. Review in fixed order; do not sample.

## Why AI code fails

- Statistical generation, not comprehension of repository architecture or business invariants.
- Corpus contamination: deprecated APIs, insecure snippets, buggy idioms reproduced as-is.
- Happy-path bias: boundaries, failures, concurrency, rollback.
- Confident tone masking defects and lowering reviewer vigilance.
- Patchwork composition: parses fine, conflicts with local symbols and contracts, invisible to most scanners.

## R1 Hallucination (HIGH density)

- Imports, modules, paths resolvable in this repository or its manifests.
- APIs, methods, parameter signatures, callbacks, internal endpoints exist.
- Constants, enum members, globals, config keys defined before use.
- No deprecated or removed API presented as current practice.
- No claimed cleanup, rollback or logging the code does not perform.
- Snippets spliced from other projects checked against local symbols and contracts.

## R2 Business logic

- Null, empty, zero, negative, oversized, duplicated, nonexistent input handled.
- Validation failure must log and inform; silent return is a defect.
- No requirement drift: unrequested features, unrelated files, over-engineering.
- Amounts, tax, state machines, approvals, inventory, idempotency, soft vs hard delete correct.
- No inverted conditions, missing branches, precedence errors, unbounded recursion.
- No existing business invariant broken.

## R3 Syntax, version, environment

- No undefined or duplicated identifiers; types consistent.
- No mixed framework or runtime generations; no mixed API eras.
- No platform-specific paths or shell assumptions that break cross-OS.
- Import and export names aligned; no duplicated helpers already in the repo.
- No conflicts with lint, type-check or build configuration.
- No breaking change to public payloads without compatibility strategy.

## R4 Dependencies and supply chain

- Every used dependency declared; lockfile in sync.
- No abandoned, vulnerable or disproportionate dependency.
- No license contamination in proprietary code.

## R5 Data, types, memory

- No floating point for money; no implicit coercion; no null dereference.
- Time zone handling consistent with UTC storage.
- Native code free of overflow and use-after-free.
- No full-table loading without paging, streaming or batching.
- Index use, transaction length, lock contention, lazy-loading traps, huge offsets, unchunked batch writes reviewed.

## R6 Async, concurrency, resources

- No missing await; no promise used as a value.
- No swallowed exception without a log.
- Loading flags, locks and handles released via try/finally on every exit path.
- No race condition, deadlock, or out-of-order application of responses.
- No leaked connection, handle, timer, subscription or stream.
- No N+1 queries.

## R7 Distributed reliability

- Writes idempotent; duplicate submission produces no side effect.
- Every external call has a timeout, bounded retry with jitter, and cascade protection.
- Cache covers penetration, breakdown, avalanche, dual-write inconsistency; no plaintext sensitive values.
- Distributed locks: TTL longer than work, renewal, guaranteed release.
- MQ covers loss, duplicate consumption, ordering, dead letters.
- Redis avoids big keys, hot keys, blocking commands, cluster-incompatible commands.
- Transactions short; large reads and writes paginated or batched; multi-step flows compensated.

## R8 Security (CWE)

- No SQL, shell, template or XSS injection from concatenated input; parameterize and escape.
- No path traversal from user-supplied segments.
- No hard-coded secret; no secret or PII in logs.
- Authentication and role checks on every data path; CORS not over-permissive.
- No vertical or horizontal escalation; tenant filter present where functional permission alone exists.
- No weak randomness, deprecated crypto or disabled certificate validation.
- Uploads validated by extension, MIME and content; no unsafe deserialization.

## R9 Tests, CI, migrations

- No same-shape mock test that can never fail.
- No deleted or bypassed lint, security gate or test to make CI green.
- Migration scripts validated and reversible.
- Logs contextual; trace propagation, metrics and alerts present.

## R10 Architecture and domain boundaries

- No business rules, SQL or transactions in controllers; no repository returning DTOs; no infrastructure depending on domain.
- No cross-module imports of internal implementation; no cycles.
- Aggregate boundaries correct; domain logic in the domain layer.
- Dependency inversion respected; core domain not bound directly to middleware or vendor SDK.
- Events carry ID, version, idempotency key; not treated as synchronous calls; chains bounded with compensation.
- Bulkhead isolation present between online traffic and offline, batch or background work.
- Sharding and routing centralized; model changes consider archival and evolution.
- Stateless services hold no local state; MQ consumers and scheduled jobs have cluster-level mutual exclusion.

## R11 Maintainability and debt

- Follows repository structure, naming and conventions.
- No oversized functions, global mutable state, meaningless names.
- No hard-coded constants, hosts or ports; configuration used.
- No dead code, unused imports, leftover commented blocks.
- Feature flags have fallback; stale branches removed after retirement.
- Resource quotas defined for cloud calls, pools and runtime limits.

## R12 Agent autonomy and developer second-order risk

- Batch-generated changes are reviewable individually; no review fatigue.
- Provenance between AI and human edits clear; accountability not blurred.
- No unauthorized edit to workflows, CI or infrastructure configuration.
- No confident tone masking a defect.
- Output not trusted without review, static analysis and tests.

## Review order

1. Scope and contract.
2. Hallucination resolution against the repository.
3. Authorization, tenant isolation, PII.
4. Security scan: secrets, dependency audit, SAST.
5. Distributed reliability.
6. Business boundaries walked manually.
7. Async state release.
8. Observability.
9. Test validity.
10. CI gate integrity.
11. Compatibility, i18n, multi-tenancy.
12. Architecture and domain boundaries.
13. Code hygiene.
14. Platform shells - apply `frontend/` or `mobile/` instructions only when their `applyTo` matches.
15. Agent-risk recheck.

> **Missing global view.** Without the repository-wide dependency graph, state explicitly that architecture and coupling risk cannot be confirmed. Never call an architecture clean from a diff fragment.

## What machines cannot close

Secret scanning, dependency audit and SAST can be automated. Hallucination resolution, business invariants, architecture boundaries and agent-risk review require a human with full repository context.

## Risk levels

- **HIGH** - data leak, money loss, crash, privilege escalation, architecture break. Block merge.
- **MEDIUM** - guaranteed failure under specific conditions, silent failure, cache inconsistency, fake tests. Fix and re-review.
- **LOW** - runs now, accrues debt. Merge with recorded TODO.
- **SUGGESTION** - no correctness impact. Optional.

## Output contract

Per finding: location, level, what breaks and under which condition, required fix. Then HIGH summary and a merge recommendation.
