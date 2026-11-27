# Pull request review - AI-generated code

## Blocking gate (any unchecked box blocks merge)

- [ ] **Hallucination** - every import, API, method, constant and config key resolved against the repository; nothing assumed to exist
- [ ] **Authorization** - authentication, role check and tenant filter present on every data path; no cross-tenant write
- [ ] **Secrets and injection** - no hard-coded secret, no secret or PII in logs, no concatenated input reaching SQL, shell, template or HTML
- [ ] **Failure paths** - every validation failure logs and informs the user; no silent return; loading flags and locks released in `finally`
- [ ] **Scope** - no unrequested feature, no unrelated file, no disabled lint, test or security gate

If any box cannot be checked because the repository-wide dependency graph was not examined, state that explicitly in the description: architecture and coupling risk remain unconfirmed.

---

## Full checklist

The full checklist is the same order as `instructions/ai-generated-code-review.instructions.md`. Trim rows that do not apply; do not delete a row that does.

### Distributed reliability

- [ ] Writes idempotent; duplicate submission produces no side effect
- [ ] External calls have timeout, bounded retry with jitter, cascade protection
- [ ] Cache handles penetration, breakdown, avalanche, dual-write inconsistency
- [ ] MQ handles loss, duplicates, ordering, dead letters; Redis avoids big keys and blocking commands
- [ ] Distributed locks: TTL longer than work, renewal, guaranteed release
- [ ] Transactions short; reads and writes paged or batched

### Business logic

- [ ] Null, empty, zero, negative, oversized, duplicated, nonexistent input handled
- [ ] Conditions, state transitions, amounts, tax, inventory, idempotency correct
- [ ] No existing business invariant broken

### Async and resources

- [ ] No missing await; no promise used as a value
- [ ] Exceptions logged, never swallowed
- [ ] No race, deadlock, ordering error or resource leak
- [ ] No N+1 queries

### Tests and CI

- [ ] Tests can actually fail; failure-path cases covered
- [ ] No gate deleted or bypassed for CI
- [ ] Migration scripts validated and reversible

### Observability

- [ ] Error logs contextual; trace ID propagated; metrics and alerts for new failure modes
- [ ] No debug logging in production

### Compatibility

- [ ] Payload changes backward compatible
- [ ] Feature flags have fallback; stale branches removed
- [ ] Multi-language and multi-tenant behavior correct

### Architecture

- [ ] Layering and dependency direction respected; no cycles
- [ ] No business rules, SQL or transactions in controllers or consumers
- [ ] Aggregate boundaries stable; domain logic in the domain layer
- [ ] Events carry ID, version, idempotency key; not treated as synchronous results
- [ ] Bulkhead isolation between online and offline work
- [ ] Sharding routing centralized; model changes consider archival
- [ ] No re-implementation of shared locks, ID generation or storage

### Code hygiene

- [ ] Follows repository structure, naming and conventions
- [ ] No oversized function, hard-coded constant or dead code

### Agent and human risk

- [ ] Change reviewable on its own; no batch-induced review fatigue
- [ ] CI and infrastructure files untouched, or change explicitly justified
- [ ] Reviewer read the diff instead of trusting the output

---

## Platform shells (keep only what applies)

### Frontend (`instructions/frontend/`)

- [ ] DOM and event binding after readiness; no unclickable overlay
- [ ] Form buttons have explicit type; no unintended submit
- [ ] Debounce and throttle on scroll, resize, input, search
- [ ] Mini program: privacy declaration, domain allowlist from config, cache schema versioned, lifecycle callbacks unbound

### Mobile (`instructions/mobile/`)

- [ ] Callbacks, timers, streams cancelled on teardown; no context leak
- [ ] Permissions on demand; refusal and permanent denial handled; privacy consent first
- [ ] No IO, decoding or heavy computation on the main thread
- [ ] Sensitive storage encrypted; database migration present
- [ ] Bridge calls null-checked and typed
- [ ] Certificate validation enabled; weak-network retry defined
- [ ] OTA signature and rollback; release build free of debug logs and PII

---

## Author self-assessment

> Risks this change may carry, and what could not be verified:

## Decision

- [ ] Pass
- [ ] Fix and re-review
- [ ] Reject - blocking gate item failed
