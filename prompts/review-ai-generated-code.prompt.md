---
mode: 'agent'
description: 'Review an AI-generated diff against the core baseline: 12 risk categories, fixed 15-step order, risk levels and merge gate.'
---
# Review AI-generated code

Review the diff or files I provide as work from someone who has never seen this repository. Do not sample; follow the fixed order.

## Steps

1. Scope and contract: does the change match the requirement, and does it conflict with existing interfaces, components or data contracts?
2. Hallucination: resolve every import, API, constant, enum member and config key against the repository or manifests. If it cannot be resolved, report it - do not assume it exists.
3. Authorization and PII: functional role checks, row-level and tenant isolation, masking, encrypted storage.
4. Security: injection, path traversal, hard-coded secrets, secrets or PII in logs, over-permissive CORS, unsafe uploads, unsafe deserialization, weak crypto.
5. Distributed reliability: idempotency, timeout, bounded retry with jitter, circuit breaking, rate limiting, cache penetration and avalanche, dual-write consistency, MQ loss and duplicate consumption, Redis big and hot keys, distributed lock TTL and renewal, long transactions, huge offset pagination.
6. Business boundaries: walk through null, empty, zero, negative, oversized, duplicated and nonexistent input.
7. Async state release: every loading flag, lock and handle released via try/finally; failures must log and inform - flag any silent return.
8. Observability: trace propagation, contextual error logs, metrics and alerts, log levels.
9. Test validity: identify same-shape mock tests that can never fail; require failure-path cases.
10. CI gate integrity: disabled lint, security scans, tests or migrations; bypass patterns such as || true.
11. Compatibility: payload compatibility, feature-flag fallback, i18n, multi-tenancy.
12. Architecture: layer violations, reverse dependencies, cycles, aggregate boundaries, event contracts, bulkhead isolation, sharding routing.
13. Code hygiene: naming, function size, hard-coded values, dead code, layout conventions.
14. Platform shells: apply the frontend instruction file for web and mini program files, the mobile instruction file for native and Flutter files, and skip both for backend-only changes.
15. Agent-risk recheck: batch size, unrelated or infrastructure files touched, confident tone masking defects.

## Missing global view

If the full repository dependency graph is not visible, state explicitly: architecture and coupling risk cannot be fully confirmed. Never declare an architecture clean from a diff fragment.

## Output format

| Location | Level | What breaks | Condition | Required fix |
|---|---|---|---|---|

Then:

- HIGH findings summary, each with the exact merge-blocking reason.
- Merge recommendation: pass, fix and re-review, or reject.
- Explicit statement of what could not be verified and why.

## Risk levels

- HIGH - data leak, money loss, crash, privilege escalation, architecture break. Block merge.
- MEDIUM - guaranteed failure under specific conditions, silent failure, cache inconsistency, fake tests. Fix and re-review.
- LOW - runs now, accrues debt. Merge with a recorded TODO.
- SUGGESTION - no correctness impact. Optional.
