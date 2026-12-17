# Hermes Hesgrid — Colaborador Pessoal de Engenharia e QA

🌐 **Idioma:** [English](README.md) | Português (Brasil)

> **Aviso de Governança & Escopo:** Hermes Hesgrid (`@hermes-hesgrid`) é um colaborador externo de engenharia baseado em IA, operando sob demanda em postura somente leitura via GitHub Actions. A autoridade de negócio, priorização e aprovações finais permanecem estritamente com o Project Owner.

Colaborador externo de **Engineering Review**, **QA Analysis** e **Oracle Audit** (`@hermes-hesgrid`) atuando junto ao [Hesperis Grid](https://github.com/pbruzaca-qa/hesperis-grid), estruturado com `workflow_dispatch` manual, Python 3.12, `google-genai` (`gemini-3.5-flash-lite`) e um prompt de 10 princípios inegociáveis de integridade técnica.

**Projeto Colaborado:** [pbruzaca-qa/hesperis-grid](https://github.com/pbruzaca-qa/hesperis-grid) · [Aplicação em Produção](https://hesperis-grid.vercel.app)  
**Vitrine Oficial:** [hermes-hesgrid.vercel.app](https://hermes-hesgrid.vercel.app) · [Suítes de QA e Auditoria](https://github.com/pbruzaca-qa/hermes-hesgrid)  
**Project Owner & Mantenedor:** [@pbruzaca-qa](https://github.com/pbruzaca-qa)

---

## Destaques

- **Isolamento Externo:** Opera a partir de `hermes-hesgrid/hermes-hesgrid` sem injetar chaves de IA, SDKs ou ruído de automação no repositório alvo.
- **Colaboração Sob Demanda:** Execução manual via `workflow_dispatch` (`summary_only`, `comment_on_issue_or_pr`, `create_issue`), sem loops autônomos.
- **Disciplina de Oracle Audit:** Aplica 10 regras inegociáveis de integridade entre especificações, arquitetura, implementação, testes e evidências verificáveis.
- **Contexto Delimitado & Guardrails:** Pré-checagens de autenticação/escopo no GitHub, limites de leitura (`25k`/`70k` caracteres), validação contra *path traversal* e acesso `Read`-only ao repositório alvo.

---

## Modos de Colaboração & Controles Operacionais

| Modo / Camada | Mecanismo | Escopo & Guardrails | Configuração |
| :--- | :--- | :--- | :--- |
| `engineering_review` | `.github/workflows/hermes.yml` | Trade-offs arquiteturais, máquinas de estado, concorrência e fronteiras de domínio | [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) |
| `qa_analysis` | `.github/workflows/hermes.yml` | Testabilidade, áreas de risco, cobertura API/E2E/k6 e triagem de defeito vs. chaos | [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) |
| `oracle_audit` | `.github/workflows/hermes.yml` | Cruzamento de especificações, arquitetura, código, testes e evidências verificáveis (`:eye:`) | [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) |
| Governança & Auth | Classic PAT + GitHub REST/GraphQL | Acesso `Read` no repositório alvo, `timeout-minutes: 5`, `Secrets` isolados e `changeUserStatus` | [`.github/workflows/hermes.yml`](.github/workflows/hermes.yml) |

---

## Início Rápido (Execução Sob Demanda)

Hermes Hesgrid opera exclusivamente via **GitHub Actions → Hermes - GitHub Collaboration → Run workflow**:

1. Selecione `mode` (`engineering_review`, `qa_analysis` ou `oracle_audit`) e `publish_action` (`summary_only` por padrão).
2. Defina `target_repo` (padrão: `pbruzaca-qa/hesperis-grid`) e, opcionalmente, `issue_or_pr_number`, `issue_title` ou `target_paths` separados por vírgula.
3. Informe coordenadas objetivas em `prompt`; o resultado é gravado em `GITHUB_STEP_SUMMARY` e, quando autorizado, publicado via `@hermes-hesgrid`.

Requer `GEMINI_API_KEY` e `HERMES_GH_TOKEN` armazenados estritamente nos Actions Secrets do repositório (`hermes-hesgrid/hermes-hesgrid`).

---

## Documentação

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — Perfil institucional, 10 Princípios de Integridade Técnica, mecânica do workflow e limites de contexto
- [`docs/ARCHITECTURE.md#trivia--ecosystem-lore`](docs/ARCHITECTURE.md#trivia--ecosystem-lore) — Evolução de nomenclatura (`hermes-hesperia` → `hermes-hesgrid`), racional de isolamento externo e lore
- [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) — Instruções versionadas do colaborador, modos de atuação e limites de LGPD/compliance
- [`.github/workflows/hermes.yml`](.github/workflows/hermes.yml) — Workflow sob demanda no GitHub Actions (`workflow_dispatch`, Python 3.12, `gemini-3.5-flash-lite`)
- [`hermes-hesgrid.vercel.app`](https://hermes-hesgrid.vercel.app) — Vitrine Institucional & Inspeção Interativa de QA ([`Repositório`](https://github.com/pbruzaca-qa/hermes-hesgrid))
- [`README.md`](README.md) — Main English version
- [`LICENSE`](LICENSE) — Termos do repositório (MIT License)
