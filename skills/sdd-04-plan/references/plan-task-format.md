# Formato da task (zero-context / bite-sized)

Cada task permite execução por engenheiro sem contexto do chat.

**Obrigatório** para: `feat`, `refactor`, `perf`; `fix` com mais de 1 arquivo.
**Opcional** (só DoD + checklist curto): `chore`, `docs`, `fix` pontual em 1 arquivo.

## Iron Law

```
NENHUM CORPO DE FUNÇÃO, CLASSE OU TESTE NOS STEPS
```

O plano descreve o desenho. O corpo nasce no `/sdd-06-execute`.

| Seção | Conteúdo |
|-------|----------|
| **Context pack** | Spec (goal/US), link às Global Constraints, padrão do repo, arquivos vizinhos, **Não fazer** |
| **Interfaces** | **Só se necessário.** **Consumes** / **Produces** com nomes/assinaturas exatos quando outra task consome o símbolo, quando tasks paralelas compartilham um tipo novo, ou quando a spec já nomeou o contrato. Caso contrário: `—` (símbolo local, nome já no As Is, ou fase de uma task só). |
| **Steps** | **Uma ação por step**, alvo **2–5 min**. Paths exatos; **comportamento** em prosa; comando + output esperado em todo step de verificação. Sem corpo de código. |

## Encaixe (Interfaces)

Travar assinatura quando:

1. Outra task consome o símbolo (Produces de Tn = Consumes de Tm), ou
2. Tasks paralelas compartilham um tipo/contrato novo, ou
3. A spec já nomeou o contrato (API, evento, tabela, flag).

Omitir (`—`) nos demais casos é válido. Faltar a assinatura quando existe consumidor = falha de plano.

Ordem entre tasks (Depende de / Bloqueia) **não** exige assinatura nova.

## Bite-size

- Step = 1 ação.
- **2–5 min** é o alvo. **2–10 min** só com justificativa numa linha no próprio step.
- Setup/scaffold da task entra no step do entregável que precisa deles. Não criar task só de “preparar ambiente”.

## O que um Step contém

- Path exato + ação (criar / modificar / testar).
- Comportamento esperado (o quê / critérios), sem fonte.
- Com `tdd: true`: ordem red → green → refactor; asserção em **uma frase** — o teste é escrito no Execute.
- Step de verificação: comando do gate/`AGENTS.md` + output esperado (FAIL/PASS) em uma linha.

## Proibido nos Steps

- Corpo de função, classe, método ou teste (bloco de código de implementação)
- TBD, TODO, "implementar depois"
- "Adicionar validação" / "tratar edge cases" sem regras em bullets ou sem Interfaces quando há consumidor
- "Similar à T02" sem repetir o desenho da task
- Tipos/funções **novos** não definidos em Interfaces desta task (quando há consumidor), nem em Global Constraints, nem no Mapa

**Commits:** sem step de commit automático.

**TDD (`tdd: true`):** ordem red → green → refactor, skill **`tdd`**. Não reabrir `tdd` nem `tdd_integracao` (decisão do `/sdd-03-specify`). No plano: só a ordem e a asserção em prosa.

**Paralelismo:** **Paralelo com** só se **Onde** for disjunto. Tasks paralelas precisam de **Interfaces** se houver contrato compartilhado novo.
