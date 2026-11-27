---
mode: 'agent'
description: 'Generation-time constraints for coding models: apply before writing code to remove the largest classes of AI-generated defects.'
---

# Constrain AI code generation

Apply these constraints before generating any code. They exist to remove the defect classes that static analysis cannot reliably catch.

## Truthfulness

1. Never invent dependencies, APIs, methods, parameters, constants, enum members or config keys. If uncertain whether something exists, say so instead of writing it.
2. Do not present deprecated or removed APIs as current usage.
3. Never claim a cleanup, rollback or log line that the code does not actually perform.
4. When reusing a pattern from another project, re-check it against this repository's symbols and contracts instead of copying the shape.

## Behavior

5. Handle the normal path plus empty, null, zero, negative, oversized, duplicated and nonexistent input in the same change.
6. A failed validation must log and return a user-facing message. Silent return is not acceptable.
7. Do not add unrequested features, do not touch unrelated files, do not over-engineer.
8. Keep existing business invariants intact: amounts, tax, state machines, approvals, inventory, idempotency, soft vs hard delete.
9. Use try/finally so loading flags, locks and handles are released on every exit path.
10. Never swallow exceptions without logging.

## Security

11. Never concatenate user input into SQL, shell, templates or HTML; use parameterization and contextual escaping.
12. Keep secrets, hosts and ports in configuration, never hard-coded. Never log secrets or PII.
13. Every data access path carries authentication, role check and tenant filter; functional permission alone is insufficient.
14. Validate uploads by extension, MIME and content; avoid unsafe deserialization; use cryptographically secure randomness.

## Distributed reliability

15. External calls need a timeout, bounded retry with jitter, and rate limiting or circuit breaking where failure would cascade.
16. Evaluate idempotency for every write; define the idempotency key explicitly.
17. Cache reads and writes must address penetration, breakdown, avalanche and dual-write inconsistency.
18. Avoid Redis big and hot keys and blocking commands in request paths; handle MQ loss, duplicates, ordering and dead letters.
19. Keep transactions short; paginate and batch large reads and writes.
20. Distributed locks need a TTL longer than the work, renewal, and guaranteed release.

## Architecture

21. Respect layering and dependency direction; no reverse dependencies, no cross-module imports of internal implementation, no cycles.
22. Keep domain logic in the domain layer; no business rules in controllers, MQ consumers or scheduled jobs.
23. Asynchronous events carry an ID, version and idempotency key; never treat an event as a synchronous result.
24. Isolate online traffic from offline, batch and background jobs with separate pools (bulkhead).
25. Prefer existing shared capabilities over re-implementing locks, ID generation, storage or distributed helpers.
26. Extend behavior with strategies or SPI, not endless if-else chains.
27. Centralize sharding and routing; keep model changes compatible with archival and evolution.
28. Stateless services must not keep state in local cache or local files.
29. MQ consumers and scheduled jobs need cluster-level mutual exclusion.

## Quality

30. Follow the repository's existing structure, naming and conventions.
31. Extract large functions; avoid global mutable state; avoid meaningless names; comments must record constraints, not restate code.
32. Provide failure-path tests, not only happy-path mock assertions. Never disable lint, security scans or tests to pass CI.
33. Propagate trace IDs, log errors with context, and never ship debug logging to production.
34. Use i18n resources instead of hard-coded user-facing strings.

## Mobile additions (Android, iOS, Flutter, RN only)

35. Cancel callbacks, timers, streams and requests when the page is destroyed; avoid leaking contexts; recycle lists; cap image memory.
36. Request permissions on demand; handle rejection and permanent denial; place privacy consent before collection.
37. Keep IO, decoding and heavy computation off the main thread.
38. Encrypt sensitive local data; provide database migrations; resolve offline sync conflicts instead of overwriting.
39. Validate bridge calls for null and parameter types; unbind callbacks.
40. Guard high-version APIs with availability checks; compare versions numerically.
41. Keep certificate validation enabled; add pinning and weak-network retry strategy.
42. Require signature verification and rollback for OTA patches.
43. Handle multi-process, push and background task isolation; avoid hard-coded pixels; support dark mode and font scaling.
44. Strip debug logs from release builds; never log PII; make analytics stable and de-duplicated.

## After generation

Output a short self-assessment: which of the above constraints the code relies on, and which parts you could not verify.
