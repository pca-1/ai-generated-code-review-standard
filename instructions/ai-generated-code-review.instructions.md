---
description: 'Full-risk review baseline for AI-generated code (Copilot, coding agents, LLMs). Applies hallucination checks, business invariants, security, distributed reliability, DDD boundaries, async resource lifecycle, test validity and platform-specific risk before code is trusted or merged.'
applyTo: '**'
---

# AI-Generated Code Review

Treat every AI-produced diff as a proposal written by someone who has never seen this repository. Review it in a fixed order; do not sample randomly.

## Root causes to keep in mind

- Probability-driven generation, not comprehension of the repository or its business invariants.
- Training corpus contamination: deprecated APIs, insecure snippets, buggy idioms.
- Happy-path bias: boundaries, failures, concurrency and rollback are weak.
- False confidence in tone, which lowers reviewer vigilance.
- Patchwork composition across projects: parses fine, conflicts with local symbols and contracts, invisible to most scanners.

## R1 Hallucination (HIGH density)

- Every imported package, module and path must be resolvable in this repository or its manifests.
- Every API, method, parameter signature, callback and internal endpoint must exist.
- Every constant, enum member, global variable and config key must be defined, not merely used.
- No deprecated or removed APIs presented as current best practice.
- No claimed cleanup, rollback or logging that the code does not actually perform.
- Cross-project snippet splicing must be checked against local symbols and contracts, not just syntax.

## R2 Business logic and requirement understanding (most frequent)

- Happy-path bias: null, empty, zero, negative, oversized, duplicated and nonexistent IDs.
- Silent failure: validation that returns without log or user feedback is a defect, not a style issue.
- Requirement drift: unrequested features, unrelated files touched, over-engineering.
- Business rules: amounts, tax, state machines, approvals, inventory, idempotency, soft vs hard delete.
- Control flow: inverted conditions, missing branches, precedence errors, unbounded recursion.
- Broken business invariants and invented behavior for ambiguous requirements.

## R3 Syntax, version, environment

- Undefined or duplicated identifiers, type conflicts.
- Mixed API generations (framework major versions, runtimes, deprecated APIs).
- Platform-specific paths, shell commands or permissions that break cross-OS.
- Import and export name mismatches; duplicated helpers that already exist in the repo.
- Missing encoding declarations leading to garbled output.
- Conflicts with lint, type-check or build configuration.
- Breaking changes to public payloads; schema evolution without compat strategy.

## R4 Dependencies and supply chain

- Used but undeclared dependencies; lockfile out of sync.
- Abandoned, vulnerable or disproportionate dependencies.
- License contamination (copyleft fragments in proprietary code).
- Mobile: SDK version conflicts, missing ABI slices, obfuscation breaking reflection or bridges.

## R5 Data, types, memory

- Floating point for money; implicit coercion; null dereference.
- Timezone handling inconsistent with UTC storage.
- Buffer overflows and use-after-free in native code.
- Full-table loading without pagination, streaming or batching.
- Index misuse, long transactions, lock contention, lazy-loading traps, huge offsets, batch writes without chunking.

## R6 Async, concurrency, resource lifecycle

- Missing `await`; promise object used as a value; ordering errors.
- Swallowed exceptions without logs.
- Loading flags and locks released only on the success path; require `try/finally`.
- Race conditions, deadlocks, out-of-order response application.
- Leaked connections, handles, timers, subscriptions, streams on any exit path.
- N+1 queries.

## R7 Distributed reliability

- Missing idempotency on writes; duplicate submission side effects.
- No timeout, no bounded retry with jitter, no circuit breaker or rate limit.
- Cache penetration, breakdown, avalanche, dual-write inconsistency, sensitive values cached in clear.
- Distributed lock: TTL shorter than work, no renewal, no release on failure.
- MQ: lost messages, duplicate consumption, ordering, unhandled dead letters.
- Redis: big keys, hot keys, `keys` / `hgetall` in hot paths, cluster-incompatible commands.
- Long transactions, huge offset pagination, missing compensation for multi-step flows.

## R8 Security (CWE)

- SQL, shell, template and XSS injection from concatenated user input.
- Path traversal from user-supplied segments.
- Hard-coded secrets; secrets or PII in logs.
- Missing authentication or role checks; over-permissive CORS.
- Vertical and horizontal privilege escalation; cross-tenant leakage where only functional permission was checked.
- Weak randomness, deprecated crypto, disabled certificate validation.
- Unrestricted uploads; unsafe deserialization.
- Mobile: missing SSL pinning, plaintext secrets in local storage, over-collection of device identifiers.

## R9 Tests, CI/CD, migrations

- Same-shape mock tests that can never fail; coverage without assertion value.
- Tests, lint or security gates disabled to make CI green; `|| true` bypasses.
- Migration scripts without validation or rollback.
- Logs without context; missing trace propagation, metrics or alerts.

## R10 Architecture and domain boundaries

- Layer violations: business rules, SQL or transactions inside controllers; repositories returning DTOs; infrastructure depending on domain.
- Cross-module imports of internal implementation; circular dependencies.
- Aggregate boundary errors, anemic domain models, entities carrying infrastructure concerns.
- Dependency inversion violated by binding core domain directly to a middleware or vendor SDK.
- Events without ID, version or idempotency key; events treated as synchronous calls; unbounded event chains without compensation.
- No bulkhead isolation: online traffic sharing thread pools or connection pools with offline jobs, so one downstream failure becomes a full outage.
- Sharding routing scattered across business code; hotspot shard keys; model changes without archival or evolution plan.
- Stateless services writing local caches or files, so scaling changes behavior.
- MQ consumers or scheduled jobs without cluster mutual exclusion, running once per instance.

## R11 Maintainability and debt

- Deviating from repository structure and conventions; oversized functions; global state abuse.
- Meaningless names; comments restating code instead of recording constraints.
- Hard-coded constants, hosts and ports instead of configuration.
- Dead code, unused imports, leftover commented blocks.
- Feature flags with inverted logic, no fallback, or stale branches after retirement.
- Missing quota limits on cloud calls, pools and runtime resources.

## R12 Web frontend

- Binding events before DOM readiness, null elements.
- Stacking and pointer-events mistakes that make buttons unclickable.
- Buttons inside forms without explicit type, causing unintended submits.
- Reading state or DOM before framework updates flush.
- Event propagation abuse; missing debounce or throttle.

## R13 Mini program

- Privacy interfaces used without privacy declaration; hard-coded domain allowlists.
- Stale cache schema after version upgrade.
- Page stack and lifecycle misuse; unbound async callbacks.
- Authorization and subscription-message logic that would fail review.

## R14 Agent autonomous-coding risk

- Bulk-generated PRs that induce review fatigue and missed defects.
- Unclear provenance between AI and human edits; blurred accountability.
- Prompt drift: the same requirement yielding inconsistent logic in different contexts.
- Unauthorized edits to workflows, CI or infrastructure configuration.
- Confident tone masking defects.

## R15 Developer second-order risk

- Output trusted without review, static analysis or tests.
- Degraded ability to spot risk after long reliance on generation.
- Unclear responsibility boundaries during incidents.

## R16 Mobile - Android, iOS, Flutter, RN

- Callbacks, timers, streams and requests still running after page destruction; leaked Activity or Context; no list recycling; unbounded image memory.
- Permissions requested in bulk; rejection and permanent-denial branches unhandled; privacy consent not前置 - placed before collection.
- IO, decoding or heavy computation on the main thread, causing ANR.
- Plaintext sensitive storage; missing database migration; hard-coded paths; offline sync conflicts overwriting data.
- Bridge calls without null checks or parameter type validation; callbacks never unbound.
- High-version APIs called without availability checks; version strings compared as strings.
- Disabled certificate validation; missing pinning; no retry strategy on weak networks.
- OTA patches without signature verification or rollback.
- Multi-process, push and background tasks ignoring process isolation.
- Hard-coded pixels, no dark mode, no font scaling, keyboard covering inputs.
- Debug logging in release builds; PII in logs; unstable or duplicated analytics.

## Review order (15 steps, do not reorder)

1. Scope and contract - change matches the requirement; no conflict with existing interfaces, components or data contracts.
2. Hallucination - resolve every import, API, constant and package against the repository.
3. Authorization and PII - functional, row-level and tenant permissions; masking; encrypted storage.
4. Security scan - secrets, dependency audit, SAST.
5. Distributed reliability - idempotency, timeout, retry, circuit breaking, cache consistency, transaction boundaries, MQ and Redis risks.
6. Business boundaries - walk empty, invalid, concurrent and duplicate input manually.
7. Async state release - `try/finally` for loading flags and locks; failures must log and inform, never return silently.
8. Observability - trace propagation, contextual error logs, metrics and alerts, log levels.
9. Test validity - reject same-shape mock tests; require failure-path cases.
10. CI gate integrity - no disabled lint, security or tests; migrations validated and reversible.
11. Compatibility - payload compatibility, feature-flag fallback, i18n, multi-tenancy.
12. Architecture boundaries - layering, dependency direction, cycles, aggregates, event contracts, bulkheads, sharding routing.
13. Code hygiene - naming, function size, hard-coded values, dead code, layout.
14. Platform shells - apply only the relevant web, mini program or mobile section.
15. Agent-risk recheck - batch size, infra edits, confidence masking.

> **Missing global view rule.** If the full repository dependency graph is not visible, state it explicitly: architecture and coupling risk cannot be fully confirmed. Never declare an architecture clean from a diff fragment.

## Output contract

For each finding: file and location, risk level, what breaks and under which condition, and the required fix. Then a HIGH-severity summary and a merge recommendation.

## Risk levels

- **HIGH** - data leak, money loss, crash, privilege escalation, architecture break. Block merge.
- **MEDIUM** - guaranteed failure under specific conditions, silent failure, cache inconsistency, fake tests. Fix and re-review.
- **LOW** - runs now, accrues debt. Merge with recorded TODO.
- **SUGGESTION** - no correctness impact. Optional.
