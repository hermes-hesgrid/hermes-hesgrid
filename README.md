# Hermes Hesgrid — Personal AI Engineering & QA Collaborator

🌐 **Language:** English | [Português (Brasil)](README.pt-BR.md)

> **Governance & Scope Notice:** Hermes Hesgrid (`@hermes-hesgrid`) is an external AI-based engineering collaborator operating on demand in read-only posture via GitHub Actions. Business authority, prioritization, and final approvals remain strictly with the Project Owner.

External collaborator for **Engineering Review**, **QA Analysis**, and **Oracle Audit** (`@hermes-hesgrid`) supporting [Hesperis Grid](https://github.com/pbruzaca-qa/hesperis-grid), structured with manual `workflow_dispatch`, Python 3.12, `google-genai` (`gemini-3.5-flash-lite`), and a system prompt enforcing 10 non-negotiable technical integrity principles.

**Collaborating Project:** [pbruzaca-qa/hesperis-grid](https://github.com/pbruzaca-qa/hesperis-grid) · [Production App](https://hesperis-grid.vercel.app)  
**Official Showcase:** [hermes-hesgrid.vercel.app](https://hermes-hesgrid.vercel.app) · [QA Suites & Audit](https://github.com/pbruzaca-qa/hermes-hesgrid)  
**Project Owner & Maintainer:** [@pbruzaca-qa](https://github.com/pbruzaca-qa)

---

## Highlights

- **External Isolation:** Operates from `hermes-hesgrid/hermes-hesgrid` without injecting AI keys, SDKs, or automation noise into the target repository.
- **On-Demand Collaboration:** Triggered manually via `workflow_dispatch` (`summary_only`, `comment_on_issue_or_pr`, `create_issue`), with no autonomous loops.
- **Oracle Audit Discipline:** Enforces 10 non-negotiable integrity rules across specifications, architecture, implementation, tests, and verifiable evidence.
- **Bounded Context & Guardrails:** GitHub auth/scope pre-flight checks, read limits (`25k`/`70k` characters), path-traversal validation, and `Read`-only access on the target repository.

---

## Collaboration Modes & Operational Controls

| Mode / Layer | Mechanism | Scope & Guardrails | Configuration |
| :--- | :--- | :--- | :--- |
| `engineering_review` | `.github/workflows/hermes.yml` | Architectural trade-offs, state machines, concurrency, and domain boundaries | [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) |
| `qa_analysis` | `.github/workflows/hermes.yml` | Testability, risk areas, API/E2E/k6 coverage, and defect vs. chaos triage | [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) |
| `oracle_audit` | `.github/workflows/hermes.yml` | Cross-verification of specs, architecture, code, tests, and verifiable evidence (`:eye:`) | [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) |
| Governance & Auth | Classic PAT + GitHub REST/GraphQL | `Read` access on the target repository, `timeout-minutes: 5`, isolated `Secrets`, and `changeUserStatus` | [`.github/workflows/hermes.yml`](.github/workflows/hermes.yml) |

---

## Quick Start (On-Demand Dispatch)

Hermes Hesgrid operates exclusively via **GitHub Actions → Hermes - GitHub Collaboration → Run workflow**:

1. Select `mode` (`engineering_review`, `qa_analysis`, or `oracle_audit`) and `publish_action` (`summary_only` by default).
2. Set `target_repo` (default: `pbruzaca-qa/hesperis-grid`) and optionally `issue_or_pr_number`, `issue_title`, or comma-separated `target_paths`.
3. Provide objective instructions in `prompt`; output is written to `GITHUB_STEP_SUMMARY` and, when authorized, published via `@hermes-hesgrid`.

Requires `GEMINI_API_KEY` and `HERMES_GH_TOKEN` stored strictly in repository Actions Secrets (`hermes-hesgrid/hermes-hesgrid`).

---

## Documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — Institutional profile, 10 Technical Integrity Principles, workflow mechanics, and context limits
- [`docs/ARCHITECTURE.md#trivia--ecosystem-lore`](docs/ARCHITECTURE.md#trivia--ecosystem-lore) — Naming evolution (`hermes-hesperia` → `hermes-hesgrid`), external isolation rationale, and lore
- [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) — Versioned collaborator instructions, collaboration modes, and LGPD/compliance boundaries
- [`.github/workflows/hermes.yml`](.github/workflows/hermes.yml) — On-demand GitHub Actions workflow (`workflow_dispatch`, Python 3.12, `gemini-3.5-flash-lite`)
- [`hermes-hesgrid.vercel.app`](https://hermes-hesgrid.vercel.app) — Institutional Showcase & Interactive QA Inspection ([`Repository`](https://github.com/pbruzaca-qa/hermes-hesgrid))
- [`README.pt-BR.md`](README.pt-BR.md) — Versão em Português (Brasil)
- [`LICENSE`](LICENSE) — Repository terms (MIT License)
