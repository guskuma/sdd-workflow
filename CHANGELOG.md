# Changelog

Todas as mudanças relevantes deste plugin são documentadas aqui.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
e o versionamento segue [SemVer](https://semver.org/lang/pt-BR/).

## Política de versão

- **MAJOR**: mudanças incompatíveis no contrato de uso (skills, `AGENTS.md`, comandos).
- **MINOR**: novas skills/comandos ou capacidades de forma retrocompatível.
- **PATCH**: correções e ajustes de texto sem mudança de comportamento.

Ao mudar comportamento, suba a versão em **todos** os manifestos (`plugin.json`,
`.cursor-plugin/plugin.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`,
`.github/plugin/marketplace.json`, `gemini-extension.json`, `package.json`) e registre aqui.

## [Unreleased]

## [2.1.0] - 2026-12-17

### Changed

- `/sdd-03-specify`: entrevista do To Be em uma pergunta por mensagem. A pergunta só entra se as decisões de que ela depende já estão fechadas (RF, restrições, edge cases, abordagens, decomposição, TDD, feature flag). Traz a resposta sugerida; "sim" aceita. Fatos do §1 e do `AGENTS.md` não voltam como pergunta. `specified` continua só depois da confirmação. Árvore completa quando a matriz pede abordagens ou `design.md`; caminho único pergunta só a decisão ainda aberta.

## [2.0.0] - 2026-12-17

### Breaking

- `/sdd-04-plan`: Steps **não** carregam corpo de função, classe ou teste. O plano é desenho
  (path, comportamento, verificação). O fonte nasce no `/sdd-06-execute`.
- Removido **`plan_depth`** (`snippets` / `contracts`), o arquivo `references/plan-depth.md`,
  o campo **Profundidade** e a “frase permitida” de contracts. Planos que passavam com snippet
  completo nos Steps passam a ser **reprovados** no gate de compliance.

### Changed

- **Interfaces** só quando necessário (outra task consome, paralelo compartilha tipo novo, ou a
  spec já nomeou o contrato); caso contrário `—`.
- **Plano de execução** (grafo/ordem) obrigatório quando há ≥2 tasks, dependência ou
  `Paralelo? = sim`.
- Compliance: corpo nos Steps = Crítico; ausência de corpo = esperado.
- Templates `tasks-template` / `spec-template`, prompts do planejador/compliance, `/sdd-05-review`,
  `prompt-implement` e Estágio 1 do Execute alinhados ao desenho sem fonte no plano.
- TDD no plano: só ordem red → green e asserção em prosa.

## [1.3.0] - 2026-10-16

### Added

- `/sdd-init` em modo update: audit contra o contrato, lista do que mudaria e upgrades só com confirmação.
- `closure.md` por spec e frontmatter `concluido` / `pr` (url, `#N`, `!N` ou `merged-local`). O histórico passa a ser `status: done` → `concluido` → `closure.md`.
- Referências de `/sdd-04-plan` (`plan-depth`, `plan-task-format`, `plan-waves`, `plan-review`) e o loop de review do `/sdd-06-execute`.

### Changed

- Ciclo de status: `draft` → `research` → `specified` → `planned` → `approved` → `executing` → `reviewed` → `documented` → `done`. O Execute exige `approved`. O 05 grava `approved`. O 06 grava `executing` antes da primeira linha de código. O 07 grava `reviewed`; reprovação volta para `executing`. O 08 para em `documented`.
- `done`, `concluido`, `pr` e `closure.md` só no `finish-branch`, depois de merge local ou de MR/PR com URL. Em seguida a skill pede o commit do fechamento: na base, sem push; na feature, com um segundo push.
- DoD da task não inclui documentação pública. Isso fica no checklist de `executions.md`.
- `/sdd-04-plan` e `/sdd-06-execute` são roteadores. Ondas só com os gatilhos de `plan-waves.md`.
- `/sdd-05-review` julga o produto. Edição de Steps, Interfaces, mapa ou `plan_depth` reroda o gate.
- TDD, feature flag e decomposição são decididos no `/sdd-03-specify`.
- Micro-plano do Execute: uma vez por fase, só se alguma task não tem Steps. O sim cobre só essas tasks.
- `iter` 5 escala sem novo fix. No execute, um dispatch com todos os Aceitos. Fora do execute, um Aceito por vez.
- `/sdd-07-spec-review` é validação da spec. O gate de merge é o do `finish-branch`.
- Em `contracts`, a única prosa extra no Step é a frase de `plan-depth.md`.
- O agente `code-reviewer` devolve o formato do Estágio 2.
- `/sdd-01-new`, com confirmação, copia os templates ausentes e substitui os alterados.
- `specs/implementation-log.md` existente fica congelado. Skills não escrevem mais nele.

### Removed

- Status `in-review`. Spec antiga com esse valor equivale a `approved`.
- Template `implementation-log-entry.md`.

## [1.2.0] - 2026-07-28

### Added

- Skill transversal `postgresql-table-design`: wrapper SDD em PT + guia técnico EN
  (tipos, indexes, constraints, partitioning, JSONB, gotchas).
- Hooks de invocação em `/sdd-03-specify`, `/sdd-04-plan` e `/sdd-06-execute` quando
  o trabalho toca schema/migrations PostgreSQL.

### Changed

- `using-sdd` e README: lista de transversais atualizada.

## [1.1.0] - 2026-07-23

### Added

- Skills transversais: `tdd` (Iron Law condicional a `tdd: true`), `receiving-review`,
  `finish-branch`, `worktrees` (opt-in no `/sdd-06-execute`), `writing-skills` (meta).
- `/sdd-06-execute`: pergunta de **worktree** antes de implementar; registro no `executions.md`.
- `/sdd-08-docs`: transição obrigatória para `finish-branch` (menu merge/MR/PR).
- `/sdd-03-specify`: Iron Law (confirmação do To Be), anti-padrão “simples demais”, red flags.
- `debugging`: instrumentação multi-camada, hipótese única, stop após ≥3 fixes; red flags.
- `verification`: gatilhos para `finish-branch`, `receiving-review` e `tdd`.
- `/sdd-04-plan` §4.2 **Plan em ondas**: checkpoints por skeleton/fase, lembrete de nova sessão,
  retomada via § Progresso do Plan; subagente **planejador** (`prompt-plan-phase.md`) **sequencial**
  escreve direto em `tasks.md`; material A–F (As Is + gate AGENTS) obrigatório para qualidade dos Steps.
- `prompt-plan-compliance.md`: escopos `skeleton` | `fase-N` | `cross` (review por onda).
- `tasks-template`: seção **Progresso do Plan (ondas)**.

### Changed

- `using-sdd`: lista de transversais e fluxo até `finish-branch`.
- Templates `sdd-tdd.md` e `prompt-implement.md`: apontam para skill `tdd` + Iron Law.
- README: tabela de skills atualizada.
- `/sdd-06-execute`: gate obrigatório **`receiving-review`** antes de qualquer `prompt-fix`
  (filtra findings Aceito/Rejeitado/Ambíguo); `prompt-receiving-review.md`; `prompt-fix`
  só recebe Aceitos. Sem dual review.
- `/sdd-04-plan` + `tasks-template`: **zero-context / bite-sized** — Global Constraints, Mapa de
  arquivos, **Interfaces** (Consumes/Produces), Steps 2–5 min; **`plan_depth`** `snippets`|
  `contracts` (Iron Law calibrada: snippet completo vs contratos/scaffold).
- `/sdd-04-plan` §4.4: gate **plan compliance** por escopo (subagente readonly, máx. 2 iterações)
  antes de `planned` / `/sdd-05-review`; `planned` só após `cross` quando ondas ativas.
- `/sdd-05-review`: checklist de Interfaces, bite-size, `plan_depth`, executabilidade isolada;
  pré-requisito alinhado a ondas + cross.

## [1.0.0] - 2026-07-23

### Breaking

- **Fusão Execute + Task review:** `/sdd-06-execute` passa a orquestrar implementação e o loop de
  revisão por task (Estágio 1 spec compliance → Estágio 2 code quality → fix). Máximo **5** iterações;
  depois escala ao dev. “Aprovada com ressalvas” também escala (não auto-aprova).
- **Subagentes padrão** no `/sdd-06-execute` (implementador, revisores, fix). Mesma sessão só se a
  plataforma não tiver `Task` ou se o dev pedir explicitamente.
- **`executions.md`:** registro **somente ao concluir** a task (não a cada iteração do loop).
- **Removido** `/sdd-07-task-review` (skill e comando).
- **Renumeração:** `sdd-08-spec-review` → `sdd-07-spec-review`; `sdd-09-docs` → `sdd-08-docs`
  (comandos `/sdd-07-spec-review` e `/sdd-08-docs`). Sem aliases dos comandos antigos.

### Added

- Prompts em `skills/sdd-06-execute/`: `prompt-implement.md`, `prompt-fix.md`,
  `prompt-spec-compliance.md`, `prompt-code-quality.md` (fonte canônica; parallel-execution referencia
  o implement).

## [0.6.0] - 2026-07-01

### Changed

- Convenção de branch no `/sdd-01-new`: `{tipo}/{ISSUE-KEY}` (sem slug); fallback `{tipo}/{slug}` apenas
  sem issue tracker. Atualizados `sdd-branch.md`, `sdd-01-new` e template do `sdd-init`.

## [0.5.0] - 2026-06-29

### Added

- **Disciplina de implementação** — 4 regras transversais em `using-sdd` (injetadas no `session-start`):
  não assumir / expor tradeoffs; código mínimo sem especulação; tocar só o necessário; critérios de
  sucesso com loop de verificação.
- Reforço por fase: `sdd-03-specify`, `sdd-05-review`, `sdd-06-execute`, `sdd-07-task-review`,
  `verification`, `sdd-08-spec-review`.
- `agents-md-contract.md`: projetos podem espelhar a disciplina em **Restrições padrão** do `AGENTS.md`.

## [0.4.0] - 2026-06-19

### Added

- `/sdd-01-new` pergunta feature flag (qualquer tipo) e registra `feature_flag` no frontmatter.
- `/sdd-04-plan` reavalia feature flag; se § Feature flags do `AGENTS.md` vazio, pergunta padrão e opt-in para atualizar o arquivo (só com confirmação expressa).
- `/sdd-init` detecta ou pergunta padrão de feature flags no bootstrap.
- § Feature flags estruturado em `agents-md-template.md` e `agents-md-contract.md`.
- Campo `feature_flag` em `spec-template.md`.

## [0.3.0] - 2026-06-18

### Added

- Template bundled `mr-template.md` em `skills/sdd-01-new/templates/` (scaffoldado em
  `specs/templates/` na primeira spec do projeto).

### Changed

- `sdd-01-new`: discovery automático de template MR/PR (`.gitlab/merge_request_templates/`,
  `.github/PULL_REQUEST_TEMPLATE*`, ou template bundled); origem registrada em `executions.md`.
- `sdd-09-docs`: mesma cascata de discovery para specs legadas; título do MR conforme convenção
  de branches no `AGENTS.md`.
- `sdd-init`: removida seção "Template de MR/PR" do `AGENTS.md` gerado — templates resolvidos
  por discovery nas skills SDD.

## [0.2.0] - 2026-06-18

### Added

- Comando `/sdd-init` e skill `sdd-init` para bootstrap automático do projeto-alvo:
  análise do repositório, geração de `AGENTS.md`, `CLAUDE.md` e `GEMINI.md`.
- Templates em `skills/sdd-init/templates/` (`agents-md-template.md`, `claude-md-template.md`,
  `gemini-md-template.md`).

### Changed

- `using-sdd` passa a sugerir `/sdd-init` quando o projeto não tiver `AGENTS.md`.

## [0.1.0] - 2026-06-17

### Added

- Fluxo SDD completo em 9 skills (`sdd-01-new` … `sdd-09-docs`) generalizado e
  desacoplado de qualquer projeto, com configuração específica via `AGENTS.md` do repo-alvo.
- Skills transversais: `using-sdd` (bootstrap), `verification`, `debugging`,
  `parallel-execution` e `commit-message`.
- Templates SDD empacotados em `skills/sdd-01-new/templates/`, scaffoldados no projeto-alvo.
- Slash commands `/sdd-0X` para Cursor/Claude/Gemini.
- Subagente `code-reviewer` (`agents/code-reviewer.agent.md`).
- Suporte multiplataforma: Cursor, Claude Code, Codex, GitHub Copilot CLI, Gemini CLI e OpenCode,
  com manifestos próprios e hook `session-start` (com wrapper `run-hook.cmd` para Windows).

[Unreleased]: https://github.com/guskuma/sdd-workflow/compare/v0.6.0...HEAD
[0.6.0]: https://github.com/guskuma/sdd-workflow/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/guskuma/sdd-workflow/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/guskuma/sdd-workflow/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/guskuma/sdd-workflow/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/guskuma/sdd-workflow/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/guskuma/sdd-workflow/releases/tag/v0.1.0
