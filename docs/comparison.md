# Completeness comparison

Compared against the two most-starred assets of this kind on GitHub:

1. **awesome-copilot** (~39k stars) - a community collection of Copilot instruction and prompt files; its generic code-review instruction is the most copied template.
2. **PR-Agent** (~13k stars) - the most popular open-source AI pull-request reviewer; an executable program, not a specification.

Scores are 0-10 and reflect coverage completeness for enterprise production systems, not popularity.

| Dimension | This standard | awesome-copilot | PR-Agent |
|---|---:|---:|---:|
| AI hallucination subtypes (fictional API, fake constants, patchwork conflicts, fake fixes) | 10 | 2 | 3 |
| Root-cause explanation of why AI code fails | 10 | 1 | 0 |
| Structured risk taxonomy (16 categories) | 10 | 4 | 5 |
| Business logic: happy-path bias, silent failure, broken invariants | 9 | 4 | 4 |
| Security CWE coverage + PII compliance | 9 | 6 | 7 |
| Distributed reliability: idempotency, cache, MQ, distributed locks, long transactions | 10 | 2 | 4 |
| DDD / microservice architecture: layering, dependency inversion, bulkheads, event contracts | 10 | 1 | 2 |
| Data, concurrency, memory, resource lifecycle | 9 | 5 | 6 |
| Web frontend | 8 | 6 | 6 |
| Mini program | 10 | 0 | 0 |
| Android / iOS / Flutter / RN | 10 | 1 | 2 |
| Generation-time constraint prompt | 10 | 3 | 1 |
| Fixed manual review workflow + missing-global-view rule | 10 | 1 | 0 |
| Risk levels + merge-gate policy | 10 | 1 | 2 |
| Ready-to-use, trimmable PR checklist | 10 | 2 | 3 |
| CI/CD, test validity, observability, feature flags | 9 | 3 | 4 |
| Executable inside CI (diff parsing, inline comments) | 0 | 0 | 10 |

## Notes on each

### awesome-copilot

Strengths: huge ecosystem, official backing, easy copy-paste snippets, good for small projects and simple front ends.

Gaps: hallucination is one line (do not invent APIs), with no treatment of fake constants, patchwork conflicts, fake fixes, agent autonomy or developer second-order risk. Distributed systems, message queues, Redis, distributed locks, long transactions, DDD boundaries and bulkhead isolation are essentially absent. Mini programs are missing entirely and mobile coverage is a handful of scattered lines. There is no review order, no risk levels, no merge-gate policy and no missing-global-view rule.

### PR-Agent

Strengths: executable, reads a PR diff, posts inline review comments, integrates with GitHub Actions, supports custom prompts and configuration.

Gaps: rules are discrete prompt fragments with no taxonomy or rationale. It only sees the diff, so it cannot judge repository-wide contracts, aggregate boundaries or broken business invariants, and it never warns that the global dependency view is missing. It covers review only, with no generation-time constraint and no risk-level based merge gate.

## How to combine them

1. This standard - team source of truth: risk taxonomy, review order, risk levels, generation constraints.
2. awesome-copilot - harvest lightweight snippets for local style and simple projects; do not use it as the primary review baseline.
3. PR-Agent - feed it `templates/pr-agent-custom-prompt.md` for first-pass automated screening, then route HIGH findings to humans.

Machines do syntax, secret scanning and pattern matching. Humans do hallucination, business invariants, architecture boundaries and agent-risk review.
