# Pull request review - AI-generated code

Trim sections that do not apply to this change; do not delete a section that applies.

## 1. Scope and contract

- [ ] Change matches the requirement; no unrequested features, no unrelated files
- [ ] No conflict with existing interfaces, components or data contracts

## 2. Hallucination (AI-specific)

- [ ] Every import, module and path resolves inside this repository
- [ ] Every API, method, parameter, enum and config key actually exists
- [ ] No deprecated API used as current practice; version matches this stack
- [ ] Cross-project snippets reconciled with local symbols and contracts
- [ ] No claimed cleanup, rollback or logging that the code does not perform

## 3. Authorization and PII

- [ ] Authentication and role checks present on every data path
- [ ] Row-level and tenant filters present; no cross-tenant leakage
- [ ] PII masked in responses and logs; secrets never logged
- [ ] Sensitive fields encrypted at rest

## 4. Security

- [ ] No hard-coded secrets; secret scan passed
- [ ] No SQL, shell, template or XSS injection; input parameterized or escaped
- [ ] No path traversal from user-supplied segments
- [ ] Unsafe deserialization, weak randomness and disabled certificate validation absent
- [ ] Uploads validated by extension, MIME and content
- [ ] Dependency audit passed; no abandoned or disproportionate package
- [ ] CORS not over-permissive

## 5. Distributed reliability

- [ ] Writes idempotent; duplicate submission produces no side effect
- [ ] Every external call has a timeout, bounded retry with jitter, and protection against cascading failure
- [ ] Cache handles penetration, breakdown, avalanche and dual-write inconsistency
- [ ] Transactions short; large reads and writes paginated or batched
- [ ] MQ handles loss, duplicates, ordering and dead letters; Redis avoids big keys and blocking commands
- [ ] Distributed locks: TTL longer than the work, renewal, guaranteed release

## 6. Business logic and boundaries

- [ ] Null, empty, zero, negative, oversized, duplicated and nonexistent input handled
- [ ] Failures log and inform the user; no silent return
- [ ] Conditions, state transitions, amounts, tax, inventory and idempotency rules correct
- [ ] No existing business invariant broken

## 7. Async, concurrency, resources

- [ ] No missing await; no promise used as a value
- [ ] Loading flags, locks and handles released via try/finally
- [ ] Exceptions logged, never swallowed
- [ ] No race condition, deadlock, out-of-order application, or resource leak
- [ ] No N+1 queries

## 8. Observability

- [ ] Error logs carry context; no vague messages
- [ ] Trace ID propagated across services
- [ ] Metrics and alerts added for new failure modes
- [ ] Log levels appropriate; no debug logging in production

## 9. Test validity

- [ ] Tests can actually fail; no same-shape mock assertions
- [ ] Failure-path and boundary cases covered
- [ ] No test, lint or security gate deleted or bypassed for CI

## 10. Compatibility, configuration, i18n

- [ ] Payload changes backward compatible
- [ ] Feature flags have fallback and stale branches cleaned
- [ ] Multi-language and multi-tenant behavior correct

## 11. Architecture and domain boundaries

- [ ] Layering respected; no business rules, SQL or transactions in controllers; no reverse dependency
- [ ] No module cycles; cross-module calls go through public contracts
- [ ] Aggregate and context boundaries stable; domain logic in the domain layer
- [ ] Events carry ID, version and idempotency key; not treated as synchronous results
- [ ] Online, offline and background work isolated with bulkheads
- [ ] Sharding routing centralized; model changes consider archival and evolution
- [ ] No re-implementation of shared capabilities (locks, ID generation, storage)

## 12. Code hygiene

- [ ] Follows repository structure, naming and conventions
- [ ] No oversized functions, meaningless names, hard-coded constants or dead code
- [ ] No unused imports or leftover commented blocks

## 13. Platform shells (keep only what applies)

### Web

- [ ] DOM timing, form submit defaults, event propagation, debounce and z-index verified

### Mini program

- [ ] Privacy declaration, domain allowlist, page stack, lifecycle callbacks unbound

### Mobile (Android / iOS / Flutter / RN)

- [ ] Callbacks, timers, streams cancelled on page destruction; no context leak
- [ ] Permissions requested on demand; rejection and permanent denial handled; privacy consent first
- [ ] No IO, decoding or heavy computation on the main thread
- [ ] Local storage encrypted; database migration present
- [ ] Bridge null checks and parameter types validated
- [ ] High-version APIs guarded; versions compared numerically
- [ ] Certificate validation enabled; pinning; weak-network retry
- [ ] List recycling, image compression, memory cap
- [ ] Offline sync conflict handling
- [ ] OTA signature and rollback
- [ ] Multi-process, push, background isolation
- [ ] Obfuscation, ABI slices, SDK conflicts checked
- [ ] Pixel scaling, dark mode, font scaling, keyboard occlusion

## 14. Agent-risk recheck

- [ ] Change reviewable on its own; no review fatigue from batch PRs
- [ ] Provenance clear; no unauthorized edit to CI or infrastructure files
- [ ] No defect masked by a confident tone

## 15. Developer second-order risk

- [ ] Reviewer actually read the diff instead of trusting the output

## Missing global view

- [ ] If the repository-wide dependency graph was not examined: architecture and coupling risk declared unconfirmed

## Author self-assessment

> Risks this change may carry:

## Decision

- [ ] Pass
- [ ] Fix and re-review
- [ ] Reject - HIGH severity finding present
