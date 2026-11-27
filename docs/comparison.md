# Completeness comparison

Compared against the two most-starred assets of this kind on GitHub:

1. **awesome-copilot** (~39k stars) - a community collection of Copilot instruction and prompt files; its generic code-review instruction is the most copied template.
2. **PR-Agent** (~13k stars) - the most popular open-source AI pull-request reviewer; an executable program, not a specification.

> The scores below are **self-assessed** by the maintainers of this repository, scored for coverage completeness on enterprise production systems, not for popularity, and not independently verified. Treat them as a stated position to argue with, not as a measurement.

| Dimension | This standard | awesome-copilot | PR-Agent |
|---|---:|---:|---:|
| AI hallucination subtypes (fictional API, fake constants, patchwork conflicts, fake fixes) | 10 | 2 | 3 |
| Root-cause explanation of why AI code fails | 10 | 1 | 0 |
| Structured risk taxonomy | 10 | 4 | 5 |
| Business logic: happy-path bias, silent failure, broken invariants | 9 | 4 | 4 |
| Security CWE coverage and PII handling | 9 | 6 | 7 |
| Distributed reliability: idempotency, cache, MQ, locks, long transactions | 10 | 2 | 4 |
| Architecture: layering, dependency direction, aggregates, bulkheads, event contracts | 10 | 1 | 2 |
| Data, concurrency, memory, resource lifecycle | 9 | 5 | 6 |
| Web frontend | 8 | 6 | 6 |
| Mini program | 10 | 0 | 0 |
| Mobile (Android, iOS, Flutter, RN) | 10 | 1 | 2 |
| Generation-time constraint prompt | 10 | 3 | 1 |
| Fixed review workflow and missing-global-view rule | 10 | 1 | 0 |
| Risk levels and merge-gate policy | 10 | 1 | 2 |
| Ready-to-use, trimmable PR checklist | 10 | 2 | 3 |
| CI/CD, test validity, observability, feature flags | 9 | 3 | 4 |
| Executable inside CI (diff parsing, inline comments) | 0 | 0 | 10 |

## Difference in kind, not just in degree

- **awesome-copilot** is a collection of fragments. Its generic review instruction is one page covering style, basic error handling and a single line about not inventing APIs. It has no review order, no risk levels, no merge policy, and essentially nothing on distributed systems, message queues, architecture boundaries, mini programs or mobile.
- **PR-Agent** is a program. It sees a diff, annotates lines and integrates with Actions, which is genuinely useful, but its rules are discrete prompt strings with no taxonomy, and it cannot judge repository-wide contracts, aggregate boundaries or broken invariants. It also has no generation-time constraints and no risk-level gate.
- **This repository** is a specification plus reusable assets. It gives the taxonomy, the fixed order, the levels, the generation constraints and the gate checklist, but it does not execute anything: exporting the rules to Semgrep, PR-Agent or a linter is the integrator's job.

## How to combine them

1. This standard - the team's source of truth for what is reviewed, in what order, and what blocks a merge.
2. awesome-copilot - harvest lightweight snippets for local style and small projects; not a primary baseline.
3. PR-Agent - feed it `templates/pr-agent-custom-prompt.md` for first-pass screening, then escalate HIGH findings to a human.

Machines do syntax, secrets and pattern matching. Humans do hallucination, business invariants, architecture boundaries and agent-risk review.
