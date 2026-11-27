# AI-Generated Code Review Standard

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-Copilot%20instructions%20%26%20prompts-green)
![Scope](https://img.shields.io/badge/scope-backend%20%7C%20web%20%7C%20mini--program%20%7C%20mobile-orange)

**A full-risk review baseline for code produced by Copilot, coding agents, or any raw LLM.**
Four artifacts in one repo: risk checklist, manual review workflow, generation-time constraint prompt, PR merge gate.

> 面向 AI 生成代码的全量风险审查基线：风险清单 + 人工审查流程 + 生成阶段约束 + PR 合入门禁，四合一。

---

## Why this exists

AI-generated code is usually syntactically valid but wrong at the engineering level: it runs locally, then breaks in production. Root causes:

- **Statistical generation, not comprehension.** The model does not know your repository-wide architecture or business invariants; it emits the most plausible-looking text.
- **Contaminated training corpus.** Deprecated APIs, insecure snippets and buggy patterns get reproduced verbatim.
- **Happy-path bias.** Boundary values, failures, concurrency and rollback are the weak spots.
- **False confidence.** Vulnerable code arrives in a confident tone, which lowers reviewer vigilance.
- **Patchwork composition.** Snippets merged from several projects parse fine yet conflict with this repo's symbols and contracts - static scanners rarely catch it.

Static analysis and SAST cannot cover all of this. A fixed manual workflow is mandatory.

## Quick start (3 steps)

1. **Constrain generation** - add `instructions/ai-generated-code-review.instructions.md` to `.github/instructions/` (or paste its rules into `.github/copilot-instructions.md`).
2. **Constrain review** - copy `templates/PULL_REQUEST_TEMPLATE.md` to `.github/PULL_REQUEST_TEMPLATE.md` so every PR carries the gate checklist.
3. **Automate the cheap part** - wire secret scanning, dependency audit and SAST into CI; keep hallucination, business invariants and architecture boundaries for humans.

> Machines handle syntax and known patterns. Humans must own contract scope, business invariants, architecture boundaries and hallucination checks.

## Repository layout

| Path | What it is | Where it goes |
|---|---|---|
| `instructions/ai-generated-code-review.instructions.md` | 16 risk categories + 15-step workflow + risk levels (EN) | `.github/instructions/` |
| `instructions/ai-generated-code-review.zh-CN.instructions.md` | Chinese edition | `.github/instructions/` |
| `prompts/review-ai-generated-code.prompt.md` | Reusable code review prompt | prompt library / agent mode |
| `prompts/constrain-ai-generated-code.prompt.md` | Generation-time constraints | `.github/copilot-instructions.md` |
| `templates/PULL_REQUEST_TEMPLATE.md` | PR merge gate checklist | `.github/PULL_REQUEST_TEMPLATE.md` |
| `templates/pr-agent-custom-prompt.md` | Rules for PR-Agent or self-hosted review bots | `custom_prompt` config |
| `docs/comparison.md` | Completeness comparison vs awesome-copilot and PR-Agent | reference |

## The 16 risk categories

| # | Category | Core question |
|---|---|---|
| 1 | Hallucination (AI-specific) | Do all imports, APIs, constants, config keys actually exist? |
| 2 | Business logic and requirement drift | Are boundaries and error paths handled, or only the happy path? |
| 3 | Syntax, version, environment | Data types and API versions consistent with this stack? |
| 4 | Dependencies and supply chain | Every import declared; no abandoned or license-incompatible package? |
| 5 | Data, types, memory | Precision, nulls, time zones, indexing, long transactions? |
| 6 | Async, concurrency, resources | Is every lock, loading flag and handle released on all paths? |
| 7 | Security (CWE) | Injection, authz, tenant isolation, PII, secrets, uploads? |
| 8 | Tests and CI/CD | Real assertions, or same-shape mock tests? Any gate bypassed? |
| 9 | Architecture and DDD boundaries | Layering, dependency direction, aggregates, event contracts, bulkheads? |
| 10 | Maintainability and debt | Naming, hard-coded constants, dead code, feature-flag fallbacks? |
| 11 | Web frontend | DOM timing, submit defaults, event handling, debounce? |
| 12 | Mini program | Privacy config, cache schema, page stack, callback unbinding? |
| 13 | Agent autonomous-coding risk | Batch PRs, traceability, unauthorized infra edits? |
| 14 | Developer second-order risk | Was the output actually read, or just trusted? |
| 15 | Distributed resilience | Idempotency, timeout, retry jitter, cache and MQ failure modes? |
| 16 | Mobile (Android/iOS/Flutter/RN) | Lifecycle leaks, ANR, permissions, update, bridging, obfuscation? |

## Risk levels and merge gate

| Level | Meaning | Merge decision |
|---|---|---|
| HIGH | Data leak, money loss, crash, privilege escalation, architecture break | **Block merge** |
| MEDIUM | Guaranteed failure under specific conditions, silent failure, cache inconsistency, fake tests | **Fix and re-review** |
| LOW | Runs now, accrues debt: naming, comments, redundancy | Merge allowed with a recorded TODO |
| SUGGESTION | No correctness impact | Optional |

## The 15-step review order

Scope and contract, hallucination, authorization and PII, security scan, distributed reliability, business boundaries, async state release, observability, test validity, CI gate integrity, compatibility, architecture boundaries, code hygiene, platform-specific shells, agent-risk recheck.

> **If you cannot see the full repository dependency graph, you must state it explicitly: architecture and coupling risk cannot be fully confirmed. Never report an architecture as clean from a diff fragment alone.**

## Format compatibility

- `*.instructions.md` carry `description` and `applyTo` frontmatter, the same shape used by GitHub Copilot custom instructions, so they are drop-in for `.github/instructions/`.
- `*.prompt.md` carry `mode` frontmatter and work as reusable prompts in prompt libraries and agent mode.
- The PR checklist is plain Markdown and works as `.github/PULL_REQUEST_TEMPLATE.md` without extra tooling.

## 使用说明（中文）

1. **约束生成**：把 `instructions/ai-generated-code-review.zh-CN.instructions.md` 放进仓库 `.github/instructions/`，Copilot 生成代码时自动受约束；也可直接把 `prompts/constrain-ai-generated-code.prompt.md` 的内容粘到 `.github/copilot-instructions.md`。
2. **约束审查**：把 `templates/PULL_REQUEST_TEMPLATE.md` 设为 `.github/PULL_REQUEST_TEMPLATE.md`，按代码类型只保留相关专项，其余删掉。
3. **自动化补位**：Secret 扫描、依赖漏洞、SAST 交给 CI；幻觉、业务不变量、DDD 架构边界必须人工评审。

风险等级：高危直接拒绝合入，中危必须修改后重审，低危可合入登记待办，建议项可选优化。

## Known limitations

1. **Not executable.** This is a specification, not a linter. Rules must be exported to Semgrep, PR-Agent or similar to run in CI.
2. **No inline good/bad code samples yet.** Only textual checks.
3. **One umbrella set.** Language-specific trimmed editions (Java, Go, Python, TS) are on the roadmap.
4. **Reviewer dependence.** Quality of the outcome still depends on a reviewer who reads the diff.

## Roadmap

- [ ] Good / Bad code samples per category
- [ ] Java / Go / Python / TS trimmed editions
- [ ] Semgrep rule set export
- [ ] English and Chinese fully parallel

## Contributing

Issues and PRs welcome. Every rule must state the failure mode it prevents; rules without a demonstrable failure mode are rejected.

## License

MIT. See [LICENSE](LICENSE).
