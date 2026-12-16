# Hermes Hesgrid — Colaborador Pessoal de Engenharia e QA

🌐 **Idioma:** [English](README.md) | [Português (Brasil)](README.pt-BR.md)

> **Aviso de Governança e Escopo:** Hermes (`@hermes-hesgrid`) é um colaborador externo de engenharia baseado em IA, operando sob demanda em postura somente leitura via GitHub Actions. A autoridade de negócio, priorização e aprovações finais permanecem estritamente com o Project Owner.

Colaborador externo de Engenharia de Software e **Oracle Audit** (`@hermes-hesgrid`) atuando junto ao [Hesperis Grid](https://github.com/pbruzaca-qa/hesperis-grid), estruturado com `workflow_dispatch` manual, Python 3.12, `google-genai` (`gemini-3.5-flash-lite`) e um prompt de 10 princípios inegociáveis de integridade técnica.

**Projeto Colaborado:** [pbruzaca-qa/hesperis-grid](https://github.com/pbruzaca-qa/hesperis-grid) · [Aplicação em Produção](https://hesperis-grid.vercel.app)

---

## Destaques

- **Isolamento Externo:** Opera a partir de `hermes-hesgrid/hermes-hesgrid` sem injetar chaves de IA, SDKs ou ruído de automação no SUT alvo.
- **Colaboração Sob Demanda:** Acionamento exclusivamente manual via `workflow_dispatch` (`summary_only`, `comment_on_issue_or_pr`, `create_issue`), sem loops autônomos.
- **Disciplina de Oracle Audit:** Impõe 10 regras rigorosas de integridade entre especificações, arquitetura, implementação, testes e evidências verificáveis.
- **Contexto Controlado & Guardas:** Pré-checagem de autenticação/escopos no GitHub, limites de leitura (`25k`/`70k` chars), proteção contra *path traversal* e permissão `Read` no SUT.

---

## Modos de Colaboração e Controles Operacionais

| Modo / Camada | Mecanismo | Escopo e Controles | Configuração |
| :--- | :--- | :--- | :--- |
| `engineering_review` | `.github/workflows/hermes.yml` | Trade-offs arquiteturais, máquinas de estado, concorrência e fronteiras de domínio | [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) |
| `qa_analysis` | `.github/workflows/hermes.yml` | Testabilidade, áreas de risco, cobertura API/E2E/k6 e triagem defeito vs. caos | [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) |
| `oracle_audit` | `.github/workflows/hermes.yml` | Verificação cruzada de specs, arquitetura, código, testes e evidências (`:eye:`) | [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) |
| Governança & Auth | Classic PAT + GitHub REST/GraphQL | Acesso `Read` no SUT, `timeout-minutes: 5`, `Secrets` isolados e `changeUserStatus` | [`.github/workflows/hermes.yml`](.github/workflows/hermes.yml) |

---

## Início Rápido (Acionamento Manual)

O Hermes executa exclusivamente via **GitHub Actions → Hermes - GitHub Collaboration → Run workflow**:

1. Selecione `mode` (`engineering_review`, `qa_analysis` ou `oracle_audit`) e `publish_action` (`summary_only` por padrão).
2. Defina `target_repo` (padrão: `pbruzaca-qa/hesperis-grid`) e, opcionalmente, `issue_or_pr_number`, `issue_title` ou `target_paths` separados por vírgula.
3. Informe coordenadas objetivas em `prompt`; a saída é gravada em `GITHUB_STEP_SUMMARY` e, quando selecionado, publicada via `@hermes-hesgrid`.

Requer `GEMINI_API_KEY` e `HERMES_GH_TOKEN` isolados nos Actions Secrets de `hermes-hesgrid/hermes-hesgrid`.

---

## Documentação

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — Perfil institucional, 10 Princípios de Integridade Técnica, arquitetura do workflow e limites de contexto *(em inglês)*
- [`docs/ARCHITECTURE.md#trivia--ecosystem-lore`](docs/ARCHITECTURE.md#trivia--ecosystem-lore) — Evolução de marca (`hermes-hesperia` → `hermes-hesgrid`), isolamento externo e contexto narrativo *(em inglês)*
- [`.github/hermes/system_prompt.md`](.github/hermes/system_prompt.md) — Instruções versionadas do colaborador, modos de atuação e diretrizes LGPD/compliance *(em inglês)*
- [`.github/workflows/hermes.yml`](.github/workflows/hermes.yml) — Workflow de colaboração sob demanda (`workflow_dispatch`, Python 3.12, `gemini-3.5-flash-lite`)
- [`README.md`](README.md) — English version
- [`LICENSE`](LICENSE) — Termos do repositório (MIT License)