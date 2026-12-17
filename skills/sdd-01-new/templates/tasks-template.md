# Tasks: {titulo}

> Spec: [spec.md](./spec.md) · Issue: PROJ-XXXX

## Global Constraints

> Valem para **todas** as tasks. Copiar **verbatim** de `spec.md` §2 (Restrições) + restrições padrão do [`AGENTS.md`](../../AGENTS.md) aplicáveis. O Context pack referencia esta seção — não reescreve.

- {restrição 1 — valor exato}
- {restrição 2 — valor exato}
- {ex.: gate iterativo = comandos do AGENTS.md; sem shadow code; …}

## Mapa de arquivos

> Preencher **antes** de detalhar as tasks. Trava responsabilidades e o corte T01/T02/…

| Path | Ação | Responsabilidade | Task |
|------|------|------------------|------|
| `src/.../Foo.<ext>` | criar / modificar | {uma frase} | T01 |
| `tests/.../FooTest.<ext>` | criar / modificar | {uma frase} | T01 |
| `src/.../Bar.<ext>` | modificar | {uma frase} | T02 |

## Progresso do Plan (ondas)

> Preencher quando o plan em ondas estiver ativo (`/sdd-04-plan`, `references/plan-waves.md`). Sessão nova retoma por esta tabela — não pelo chat.

| Onda | Escopo | Status | Compliance | Nota |
|------|--------|--------|------------|------|
| 0 | Skeleton (Constraints + Mapa + Fases) | pending \| ✅ | — / ✅ skeleton | |
| 1 | Fase 1 detalhe | pending \| ✅ | — / ✅ fase-1 | |
| 2 | Fase 2 detalhe | pending \| ✅ | — / ✅ fase-2 | |
| final | cross | pending \| ✅ | — / ✅ cross | `planned` só após esta |

## Plano de execução

> Obrigatório quando há **duas ou mais tasks**, dependência ou `Paralelo? = sim`. Uma task só: sem grafo de agentes.

### Fases

> Com **≥ 5 tasks**, fases são obrigatórias. Execute com `/sdd-06-execute` informando a fase (ex.: `Fase 1`).

| Fase | Tasks | Depende de | Paralelo? | Modo execução |
|------|-------|------------|-----------|---------------|
| 1 | T01, T02 | — | sim | `parallel-execution` ou `/sdd-06-execute` sequencial |
| 2 | T03 | Fase 1 | — | `/sdd-06-execute` |

> **Paralelo? = sim** só se as colunas **Onde** forem disjuntas (sem overlap de arquivos).

### Feature flag

| Propriedade | Default | Task |
|-------------|---------|------|
| `{flag}.enabled` | `false` | T0X |

Ou: **N/A** — {justificativa}. Padrão de flags: ver [`AGENTS.md`](../../AGENTS.md).

### Impactos (resumo)

| Mudança | Intencional | Risco não intencional |
|---------|-------------|----------------------|
| | | |

### Grafo de dependências

```
T01 ──┬──> T03
T02 ──┘
```

---

## T01: {título} — exemplo com Interfaces travadas (T02 consome)

| Campo | Valor |
|-------|-------|
| **Entregável** | O que existe ao final (arquivo, endpoint, teste) |
| **Onde** | Paths exatos (ex.: `src/.../FooService.<ext>`) |
| **Depende de** | — |
| **Bloqueia** | T02 |
| **Paralelo com** | — |
| **Requisitos** | RF/US da spec |

### Context pack

> Executor **sem** histórico do chat: implementar só com Global Constraints + esta task (Context pack + Interfaces + Steps).

- **Spec:** [spec.md](./spec.md) §2 goal …, US-…
- **Constraints:** ver [Global Constraints](#global-constraints) (não recopiar — só exceções locais se houver)
- **Padrão do repo:** {ex.: camada de entrada delega ao serviço; imitar `ExemploExistente`}
- **Arquivos vizinhos:** {1–2 exemplos existentes}
- **Não fazer:** {non-goals + fora do escopo desta task}

### Interfaces

> Travar assinatura **só se** outra task consome, tasks paralelas compartilham tipo novo, ou a spec já nomeou o contrato. Senão: `—`.

- **Consumes:** —
- **Produces:** `function retry<T>(op: () => T, times = 3): T` — lança após esgotar tentativas

### O que será feito

- ...

### Steps

> **Bite-sized:** 1 ação por step, alvo **2–5 min**. Exceção 2–10 min só com justificativa no step.  
> **Iron Law:** nenhum corpo de função, classe ou teste nos Steps. Path + comportamento + verificação.  
> Sem TBD, "adicionar validação" sem regras, ou "similar à T02" sem repetir o desenho. Sem step de commit automático.

- [ ] **Step 1: Escrever teste que falha** (`tdd: true` ou N/A integração)

Path: `tests/.../FooTest.<ext>`. Asserção: após 3 falhas, `retry` lança; com sucesso na 2ª tentativa, retorna o valor. Fonte do teste: Execute.

- [ ] **Step 2: Rodar teste — confirmar FAIL**

```
# comando de teste único do projeto (ver AGENTS.md — Gate de qualidade)
```

Esperado: FAILURE — {motivo, ex.: "retry is not defined"}

- [ ] **Step 3: Implementação mínima**

Path: `src/.../Foo.<ext>`. Comportamento: `retry` conforme Produces; sem retry infinito; sem mudar callers fora de Onde. Fonte: Execute.

- [ ] **Step 4: Rodar teste — confirmar PASS**

```
# comando de teste do projeto (ver AGENTS.md)
```

Esperado: SUCCESS, 0 falhas

- [ ] **Step 5: Gate iterativo da task**

```
# comandos de gate iterativo (AGENTS.md)
```

Esperado: exit 0 — {evidência-chave}

### Definição de pronto (DoD)

- [ ] Steps concluídos
- [ ] Interfaces Consumes/Produces respeitadas (quando travadas)
- [ ] Código + testes
- [ ] Gate iterativo verde (skill `verification` em `executions.md`)
- [ ] Revisão do `/sdd-06-execute` aprovada (Estágio 1 + Estágio 2 + receiving-review quando houver fix)
- [ ] Sem shadow code (tudo rastreável na spec)

Documentação pública não é DoD desta task. Ela entra no checklist de `executions.md`, na fase `/sdd-08-docs`.

### Notas de execução

<!-- Preenchido em executions.md -->

---

## T02: {título} — exemplo Interfaces `—` (sem consumidor novo; só ordem)

| Campo | Valor |
|-------|-------|
| **Entregável** | ... |
| **Onde** | `src/.../Bar.<ext>` |
| **Depende de** | T01 |
| **Bloqueia** | — |
| **Paralelo com** | — |
| **Requisitos** | RF/US |

### Context pack

- **Spec:** …
- **Constraints:** ver [Global Constraints](#global-constraints)
- **Padrão do repo:** …
- **Arquivos vizinhos:** …
- **Não fazer:** …

### Interfaces

- **Consumes:** `retry` de T01 (assinatura em T01 Produces)
- **Produces:** —

> Se T02 não expusesse nada a T03 e só usasse um nome já no As Is, Consumes/Produces poderiam ser ambos `—`. Ordem (Depende de T01) não exige assinatura nova além do que T01 já produziu.

### Steps

- [ ] **Step 1: …** Path + comportamento. Sem corpo de código.
- [ ] **Step 2: Verificar** — comando do `AGENTS.md` + esperado.

### Definição de pronto (DoD)

- [ ] Steps concluídos
- [ ] … (igual ao bloco DoD de T01)

---

## T0N: ...

<!-- Repetir bloco por task -->
