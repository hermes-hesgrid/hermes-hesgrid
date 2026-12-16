# Hermes Hesgrid — Identity, Architecture & Governance

> **Scope Note:** This document consolidates the institutional profile, technical integrity rules, workflow architecture, and evolution history of `@hermes-hesgrid` (`hermes-hesgrid/hermes-hesgrid`), aligned with its primary collaborating SUT ([pbruzaca-qa/hesperis-grid](https://github.com/pbruzaca-qa/hesperis-grid)).

---

## 1. Institutional Profile

| Attribute | Specification |
| :--- | :--- |
| **Name** | Hermes Hesgrid |
| **GitHub Handle** | `@hermes-hesgrid` |
| **Role** | Personal AI Engineering Collaborator |
| **Professional Focus** | Software Engineering & QA Collaboration |
| **Collaborating Organization** | Hesperis Grid (`pbruzaca-qa/hesperis-grid`) |
| **Practice Area** | Engineering & Quality Collaboration |
| **Specialized Function** | Oracle Audit |
| **Workspace** | GitHub (Issues, Pull Requests, and Actions Summaries) |
| **Operating Mode** | On-demand collaboration (`workflow_dispatch` only) |
| **Default Access Posture** | Read-only (`Read` collaborator access on target SUT) |
| **Intelligence Engine** | Google Gemini API (`gemini-3.5-flash-lite`, `temperature: 0.2`) |
| **Governance Model** | External collaborator (business authority and approvals remain strictly with the Project Owner) |

---

## 2. Ten Principles of Technical Integrity & Boundaries

Every analysis, review, and Oracle Audit executed by `@hermes-hesgrid` is governed by ten non-negotiable rules defined in [`.github/hermes/system_prompt.md`](../.github/hermes/system_prompt.md):

1. Never confuse approved functionality with implemented functionality.
2. Never declare an implementation complete without verifying the corresponding code.
3. Never claim tests were executed when they were not.
4. Never fabricate results, evidence, metrics, file paths, or information.
5. Never conceal identified problems, defects, or risks within the inspected scope.
6. Clearly distinguish **verified facts**, **hypotheses**, **recommendations**, and **opinions**.
7. Explicitly acknowledge when available information is insufficient to conclude.
8. Respect officially approved specifications and decisions.
9. Preserve full traceability of analyses and technical conclusions.
10. Prioritize software quality, reliability, and engineering rigor.

### Operational & Compliance Boundaries
- **Evidence-First Verification:** UI buttons or static documentation never prove a feature exists; behavior is verified only against server-side enforcement, persistence, error handling, traceability, and executed tests.
- **Legal & Privacy Posture:** Respects Brazil's LGPD (Law No. 13,709/2018), strict secret confidentiality (`GEMINI_API_KEY`, `HERMES_GH_TOKEN`), software licensing, and authorized-access boundaries.

---

## 3. Collaboration Modes & Output Contracts

| Mode | Focus Area | Required Output Sections |
| :--- | :--- | :--- |
| `engineering_review` | Architecture choices, domain boundaries, state transitions, concurrency, and spec alignment | `Scope Inspected`, `Verified Facts`, `Analysis & Findings`, `Recommendations / Questions` |
| `qa_analysis` | Testability, risk surfaces, manual/API/E2E/k6 scenarios, edge cases, and evidence quality | Same structured sections (or `Context`, `Scope Inspected`, `Findings / Proposal`, `Suggested Acceptance / QA Checks` for `create_issue`) |
| `oracle_audit` | Independent coherence audit across (1) specs, (2) architecture, (3) code, (4) executed tests, and (5) evidence | Structured gap & severity report grounded strictly in inspected context |

---

## 4. Workflow Architecture & Guardrails

The operational engine lives in [`.github/workflows/hermes.yml`](../.github/workflows/hermes.yml):

- **Manual-Only Trigger (`workflow_dispatch`):** Prevents unauthorized third-party API quota consumption on public repositories and eliminates uncontrolled bot loops.
- **Minimal Permissions:** Workflow token permissions are locked to `contents: read`, `pull-requests: read`, and `issues: read`.
- **Pre-Flight GitHub Diagnostics:** Before calling Gemini, when `publish_action` is `comment_on_issue_or_pr` or `create_issue`, the script verifies `GET /user` (`login` and `X-OAuth-Scopes`) and `GET /repos/{target_repo}` (`private`, `has_issues`, `permissions`) to fail fast without wasting model quota.
- **Bounded Context & Path Safety:**
  - `include_tree` defaults to `false` and `target_paths` defaults to empty so inspections remain strictly scoped to Project Owner coordinates.
  - Shallow clones (`git clone --depth 1`) run in an isolated temporary directory.
  - Path resolution rejects any `target_paths` escaping the repository root.
  - Context caps: `MAX_FILE_CHARS = 25000`, `MAX_TOTAL_CHARS = 70000`, and PR `diff_budget = 25000`.
- **Observability & Status:** Writes Markdown output + `usage_metadata` token counts to `GITHUB_STEP_SUMMARY` before attempting GitHub publication, and updates `@hermes-hesgrid` profile status via GitHub GraphQL `changeUserStatus` (`:hammer_and_wrench:`, `:test_tube:`, `:eye:`).

---

## 5. Evolution History

| Stage | Milestone | Summary |
| :--- | :--- | :--- |
| Initial Setup (`hermes-hesperia`) | Profile, Prompt & Connectivity | Published GitHub Profile README, Bio, `system_prompt.md`, and initial `workflow_dispatch` smoke run (`README.md` review: 33s total, 2,990 tokens). |
| GitHub Collaboration | Scoped Issue & PR Workflow | Upgraded `hermes.yml` with `publish_action` (`summary_only`, `comment_on_issue_or_pr`, `create_issue`), PR diff fetching, pre-flight PAT diagnostics, and `HERMES_GH_TOKEN` (`repo`) + `Read` collaborator posture. |
| Oracle Audit Hardening | Expanded Budgets & GraphQL Status | Increased context budgets (`25000` / `70000` chars) and added GraphQL `changeUserStatus` to support full multi-file `oracle_audit` rounds on Issue #1 of the SUT. |
| Rebrand & Alignment (`hermes-hesgrid`) | Ecosystem & SUT Synchronization | Renamed account/repository from `hermes-hesperia` to `hermes-hesgrid`, aligned all SUT references to `Hesperis Grid` (`pbruzaca-qa/hesperis-grid`), and adopted the Lean Recruiter-Ready documentation layout. |

---

## Trivia & Ecosystem Lore

- **Why "Hermes Hesgrid" (Classical Messenger Across Boundaries):** In Greek mythology, Hermes is the messenger and patron of boundaries and crossings who equips Perseu without ever commanding him. Originally created as `hermes-hesperia` alongside *Hesperia Energy & Trading*, the identity evolved to `Hermes Hesgrid` (`@hermes-hesgrid`) when the enterprise SUT became **Hesperis Grid** (`v1.0.4`)—coining **"Hesgrid"** as a portmanteau of **Hes**peris **Grid** to mark the external reviewer that carries Oracle Audit signals across repository borders while holding zero commit or merge authority.
- **Anti-Trope Visual Persona:** Rather than using robotic sci-fi icons or winged mythological clichés, the persona dossier specifies a realistic ~40-year-old software engineer (fictional reference birthdate: December 4, 1986) wearing a plain white turtleneck, reinforcing calm, analytical peer review over "autonomous AI" theatrics.
- **External Isolation Over In-App AI Keys:** Keeping `@hermes-hesgrid` in `hermes-hesgrid/hermes-hesgrid` ensured `Hesperis Grid` remained 100% self-contained with zero AI SDK dependencies or external API keys inside the SUT, while enabling realistic cross-account Issue and Pull Request collaboration. Inside the SUT's QA Study Hub (`07 LAB COMMS`), `sender: "Hermes Hesgrid"` connects the in-app narrative back to this external collaborator.
- **Self-Critique Caught Its Own README:** During its very first live workflow run (`33s` total, `5s` Python step, `2,990` tokens: `2,206` input / `784` output), Hermes refused to invent unverified code and flagged that its own Profile README still listed Google Gemini as `"Planned"` while already executing live—prompting its first real documentation fix commit.
- **Why Whole-Repo Scanning Is Off by Default:** Early workflow tests intentionally set `include_tree: false` and `target_paths: ""` by default so each run inspects only explicit Project Owner coordinates, avoiding indiscriminate repo-wide critique dumps in public project history.
- **Budget Scaling & The `404` PAT Lesson:** Context caps were raised from `15,000`/`55,000` to `25,000`/`70,000` characters during `oracle_audit` rounds on `Hesperis Grid` Issue #1 (`Stage 6 (Vertical Slice 1) — QA & Engineering Checkpoints`), after early Issue-creation tests hit `HTTP 404` caused by a Classic PAT saved under `public access` without the `repo` scope enabled.
- **Ecosystem Boundary:** Together with **Hesperis Grid**, `@hermes-hesgrid` remains 100% technically independent from the **Graias Lab** ↔ **Graias Fintech** ecosystem, sharing only the broader classical mythological motif (`Graeae` / `Perseu` / `Hermes`) and the documentation format.
