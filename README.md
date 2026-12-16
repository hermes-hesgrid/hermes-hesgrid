# Hermes Hesgrid — Personal AI Engineering Collaborator

🌐 **Language:** [English](README.md) | [Português (Brasil)](README.pt-BR.md)

> **Governance & Scope Notice:** Hermes (`@hermes-hesgrid`) is an external, read-only-by-default AI engineering collaborator operating on-demand via GitHub Actions. Business authority, prioritization, and final approvals remain strictly with the Project Owner.

External Software Engineering and **Oracle Audit** collaborator (`@hermes-hesgrid`) supporting [Hesperis Grid](https://github.com/pbruzaca-qa/hesperis-grid), built on manual `workflow_dispatch`, Python 3.12, `google-genai` (`gemini-3.5-flash-lite`), and a strict 10-principle technical integrity prompt.

**Collaborating Project:** [pbruzaca-qa/hesperis-grid](https://github.com/pbruzaca-qa/hesperis-grid) · [Live Production App](https://hesperis-grid.vercel.app)

---

## Highlights

- **External Isolation:** Operates from `hermes-hesgrid/hermes-hesgrid` with zero AI keys, SDKs, or workflow noise embedded in the target SUT.
- **On-Demand Collaboration:** Manual `workflow_dispatch` execution (`summary_only`, `comment_on_issue_or_pr`, `create_issue`) with no autonomous loops.
- **Oracle Audit Discipline:** Enforces 10 non-negotiable integrity rules across specifications, architecture, implementation, tests, and evidence.
- **Scoped Context & Guards:** Pre-flight GitHub auth/scope checks, bounded file/diff budgets (`25k`/`70k` chars), path-traversal validation, and `Read`-only SUT access.

---

## Collaboration Modes & Operational Controls

| Mode / Layer | Mechanism | Scope & Guardrails | Configuration |
| :--- | :--- | :--- | :--- |
| `engineering_review` | `.github/workflows/hermes.yml` | Architecture trade-offs, state machines, concurrency, and domain boundaries | [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) |
| `qa_analysis` | `.github/workflows/hermes.yml` | Testability, risk areas, API/E2E/k6 coverage, and defect vs. chaos triage | [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) |
| `oracle_audit` | `.github/workflows/hermes.yml` | Cross-check of specs, architecture, code, tests, and verifiable evidence (`:eye:`) | [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) |
| Governance & Auth | Classic PAT + GitHub REST/GraphQL | `Read` access on SUT, `timeout-minutes: 5`, isolated `Secrets`, `changeUserStatus` | [`.github/workflows/hermes.yml`](.github/workflows/hermes.yml) |

---

## Quick Start (On-Demand Dispatch)

Hermes runs exclusively via **GitHub Actions → Hermes - GitHub Collaboration → Run workflow**:

1. Select `mode` (`engineering_review`, `qa_analysis`, or `oracle_audit`) and `publish_action` (`summary_only` by default).
2. Set `target_repo` (default: `pbruzaca-qa/hesperis-grid`) and optionally `issue_or_pr_number`, `issue_title`, or comma-separated `target_paths`.
3. Provide focused coordinates in `prompt`; output is written to `GITHUB_STEP_SUMMARY` and, when authorized, published via `@hermes-hesgrid`.

Requires `GEMINI_API_KEY` and `HERMES_GH_TOKEN` stored strictly in repository Actions Secrets (`hermes-hesgrid/hermes-hesgrid`).

---

## Documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — Institutional profile, 10 Technical Integrity Principles, workflow mechanics, and context budgets
- [`docs/ARCHITECTURE.md#trivia--ecosystem-lore`](docs/ARCHITECTURE.md#trivia--ecosystem-lore) — Naming evolution (`hermes-hesperia` → `hermes-hesgrid`), external isolation rationale, and lore
- [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) — Versioned collaborator instructions, collaboration modes, and LGPD/compliance boundaries
- [`.github/workflows/hermes.yml`](.github/workflows/hermes.yml) — On-demand GitHub Actions workflow (`workflow_dispatch`, Python 3.12, `gemini-3.5-flash-lite`)
- [`README.pt-BR.md`](README.pt-BR.md) — Versão em Português (Brasil)
- [`LICENSE`](LICENSE) — Repository terms (MIT License)
