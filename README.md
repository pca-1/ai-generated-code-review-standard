# AI-Generated Code Review Standard

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-Copilot%20instructions%20%26%20prompts-green)
![Version](https://img.shields.io/badge/version-v0.1.0-blue)

**A full-risk review baseline for code produced by Copilot, coding agents, or any raw LLM.**
Four artifacts in one repo: risk checklist, fixed review workflow, generation-time constraints, PR merge gate.

> AI 生成代码的全量风险审查基线：风险清单 + 固定审查顺序 + 生成阶段约束 + PR 合入门禁。

---

## Why this exists

AI-generated code is usually syntactically valid but wrong at the engineering level: it runs locally, then breaks in production. Root causes:

- **Statistical generation, not comprehension.** The model does not know your repository-wide architecture or business invariants; it emits the most plausible-looking text.
- **Corpus contamination.** Deprecated APIs, insecure snippets and buggy idioms are reproduced as-is.
- **Happy-path bias.** Boundary values, failures, concurrency and rollback are the weak spots.
- **Confident tone.** Vulnerable code arrives confidently, which lowers reviewer vigilance.
- **Patchwork composition.** Snippets merged across projects parse fine yet conflict with this repo's symbols and contracts; static scanners rarely catch it.

## Quick start (3 steps)

1. **Constrain generation** - copy `instructions/` into `.github/instructions/`, or paste `prompts/constrain-ai-generated-code.prompt.md` into `.github/copilot-instructions.md`.
2. **Constrain review** - copy `templates/PULL_REQUEST_TEMPLATE.md` to `.github/PULL_REQUEST_TEMPLATE.md`.
3. **Automate the cheap part** - secrets, dependency audit and SAST go to CI; hallucination, invariants and architecture boundaries stay human.

## Layout

| Path | What it is | Auto-applies to |
|---|---|---|
| `instructions/ai-generated-code-review.instructions.md` | Core baseline: 12 categories, review order, risk levels | everything (`**`) |
| `instructions/frontend/ai-generated-code-review-frontend.instructions.md` | Web and mini program rules | `*.tsx, *.jsx, *.vue, *.svelte, *.wxml, *.wxss, *.css, *.scss` |
| `instructions/mobile/ai-generated-code-review-mobile.instructions.md` | Android, iOS, Flutter, RN rules | `*.kt, *.java, *.swift, *.m, *.mm, *.dart` |
| `prompts/review-ai-generated-code.prompt.md` | Diff-level review prompt with mandatory unverified-items statement | manual / agent mode |
| `prompts/constrain-ai-generated-code.prompt.md` | 44 generation-time constraints | paste into repo instructions |
| `templates/PULL_REQUEST_TEMPLATE.md` | Merge gate: 5 blocking checks, then the full checklist | `.github/PULL_REQUEST_TEMPLATE.md` |
| `templates/pr-agent-custom-prompt.md` | First-pass screening for PR-Agent or a self-hosted bot | bot config |
| `docs/standard.zh-CN.md` | Full Chinese reference document, **not auto-loaded** | human reading |
| `docs/comparison.md` | Self-assessed coverage comparison vs awesome-copilot and PR-Agent | reference |
| `collections/ai-generated-code-review.yml` | Collection index in the awesome-copilot collection format | reference |

The split follows `applyTo`: a backend repository loads only the core file, a frontend repository loads the core plus frontend file, and mobile rules never leak into unrelated code reviews.

## The 12 core categories

| # | Category | Core question |
|---|---|---|
| 1 | Hallucination | Do all imports, APIs, constants and config keys exist? |
| 2 | Business logic | Boundaries and failure paths handled, or only the happy path? |
| 3 | Syntax, version, environment | Consistent with this stack's versions and build? |
| 4 | Dependencies | Every import declared; nothing abandoned or license-incompatible? |
| 5 | Data and memory | Precision, nulls, time zones, indexes, transaction length? |
| 6 | Async and resources | Every lock, flag and handle released on all paths? |
| 7 | Distributed reliability | Idempotency, timeout, retry, cache, MQ, locks? |
| 8 | Security | Injection, authz, tenant isolation, PII, secrets, uploads? |
| 9 | Tests and CI | Real assertions, or same-shape mocks? Any gate bypassed? |
| 10 | Architecture | Layering, dependency direction, aggregates, events, bulkheads? |
| 11 | Maintainability | Naming, hard-coded values, dead code, flag fallbacks? |
| 12 | Agent and human risk | Batch PRs, provenance, unauthorized infra edits, blind trust? |

## Risk levels and merge gate

| Level | Meaning | Decision |
|---|---|---|
| HIGH | Data leak, money loss, crash, privilege escalation, architecture break | **Block merge** |
| MEDIUM | Guaranteed failure under a specific condition, silent failure, cache inconsistency, fake tests | **Fix and re-review** |
| LOW | Runs now, accrues debt | Merge with recorded TODO |
| SUGGESTION | No correctness impact | Optional |

## Non-negotiable rule

> If you cannot see the repository-wide dependency graph, say so explicitly: architecture and coupling risk cannot be confirmed. Never declare an architecture clean from a diff fragment alone.

## 使用说明（中文）

1. **约束生成**：把 `instructions/` 整个目录放进仓库 `.github/instructions/`，Copilot 按 `applyTo` 只加载与当前文件相关的规则。
2. **约束审查**：`templates/PULL_REQUEST_TEMPLATE.md` 设为 `.github/PULL_REQUEST_TEMPLATE.md`，顶部 5 条是阻断项，下面是查证清单。
3. **自动化补位**：Secret 扫描、依赖漏洞、SAST 交给 CI；幻觉、业务不变量、架构边界必须人工评审。
4. 团队培训与对内外宣贯用 `docs/standard.zh-CN.md`，它不参与自动加载。

风险等级：高危直接拒绝合入，中危必须修改后重审，低危可合入登记待办，建议项可选优化。

## Known limitations

1. **Not executable.** A specification, not a linter. Export rules to Semgrep or PR-Agent to run in CI.
2. **Rules still need human judgement.** Coverage is bounded by whether the reviewer reads the diff.
3. **No good/bad code samples yet.** Textual checks only.
4. **No pinned releases yet.** Tagged versions are on the roadmap; until then treat `main` as a moving baseline.

## Roadmap

- [ ] Good / Bad code samples per category
- [ ] Java / Go / Python / TS trimmed editions
- [ ] Semgrep rule export
- [ ] Tagged releases (`v0.1.0` onward)

## Contributing

Issues and PRs welcome. A new rule must name the failure mode it prevents; rules without a demonstrable failure mode are declined.

## License

MIT. See [LICENSE](LICENSE).
