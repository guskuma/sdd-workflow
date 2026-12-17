# Prompt — Plan compliance (subagente readonly)

Usar no fim de cada **onda** de `/sdd-04-plan` (e na onda final `cross`), **antes** de `status: planned` e de sugerir `/sdd-05-review`. Subagente **não altera** `tasks.md` / `spec.md` — só revisa. O orquestrador aplica correções. Substituir `{...}`.

- **1ª passada** do escopo: Task **novo** (fresco) com o pacote integral abaixo.
- **2ª passada** (após correção do orquestrador): **preferir retomada** do mesmo revisor com o bloco **delta**; Task novo com pacote integral se não houver continuação.

## Modo delta (retomada — 2ª passada do mesmo escopo)

```
## Plan compliance — delta — escopo {skeleton | fase-N | cross}

NÃO edite arquivos. Você já revisou este escopo; Críticos da passada anterior estão FECHADOS salvo o que o orquestrador não corrigiu.

### Fechado / ainda aberto
{colar Críticos da 1ª passada + o que o orquestrador diz ter corrigido}

### O que mudou em tasks.md / §5
{trechos ou seções alteradas — só o delta}

### Verificar agora
1. Cada Crítico aberto foi resolvido no delta?
2. A correção introduziu placeholder, corpo de código, Interface quebrada ou Step sem comportamento no escopo tocado?
3. (fase-N/cross) Nomes Consumes/Produces ainda consistentes no que mudou?

### Retornar (mesmo formato fixo)
**Escopo:** …
**Resultado:** ✅ | ❌
**Crítico:** … | "nenhum"
**Melhoria:** …
**Zero-context:** …
**Evidência:** paths/seções do delta
```

## Modo Task novo / 1ª passada (pacote integral)

```
Você revisa o PLANO SDD (não código). NÃO edite arquivos. NÃO implemente.

## Escopo desta review
{skeleton | fase-N | cross}

- skeleton → só Global Constraints, Mapa, tabela de Fases (títulos/IDs), impactos; NÃO exigir Steps
- fase-N → Constraints + Mapa + tasks **detalhadas da Fase {N}** + Interfaces/Produces das fases das quais {N} depende; NÃO reler Steps de outras fases
- cross → cobertura RF/US global + consistência de nomes Interfaces entre fases + grafo/ordem quando ≥2 tasks; NÃO re-auditar cada Step já ✅ em fase-N

## Material (ler de verdade — só o necessário ao escopo)
- Pasta da spec: {caminho-pasta-spec}
- tasks.md: seções do escopo acima
- spec.md: §2/§4 filtrados ao escopo (skeleton/cross: visão geral; fase-N: RF/US da fase)
- design.md se existir e for relevante ao escopo
- AGENTS.md (só gate / restrições padrão)

## Premissa
O executor no /sdd-06-execute será um subagente com ZERO contexto do chat.
O plano é desenho: comportamento + encaixe só se necessário. Corpo de código nos Steps = falha.
tipo da spec: {feat|fix|…}

## Checklist (adaptar ao escopo)

### Cobertura (skeleton + cross + fase-N)
1. Cada RF / US / critério de sucesso do escopo tem task (e Step, se fase-N/cross) rastreável?
2. Non-goals e restrições não são violados?
3. Edge cases cobertos ou N/A justificado? (fase-N/cross)

### Estrutura zero-context
4. Global Constraints + Mapa presentes? (skeleton+)
5. (fase-N) Cada task obrigatória tem Context pack + Interfaces + Steps?
6. (fase-N/cross) Interfaces: assinatura só quando há consumidor; Produces de Tn = Consumes de Tn+1 (nomes idênticos)? Interfaces `—` sem consumidor = ok.

### Bite-size + Iron Law (fase-N only; cross só se spotting óbvio)
7. Steps = 1 ação, alvo 2–5 min?
8. Steps descrevem path + comportamento + verificação (comando + esperado) — **sem** corpo de função/classe/teste?
9. Corpo de código nos Steps → **Crítico**
10. Placeholders proibidos? (TBD, "similar à T0X", "adicionar validação" sem regras)

### Coordenação e executabilidade
11. (fase-N) Dá para implementar UMA task só com Constraints + Mapa + aquela task (comportamento + Interfaces se travadas)?
12. (cross / ≥2 tasks) Grafo ou ordem Depende de / Paralelo presente quando necessário?
13. Paralelismo: Paralelo?=sim só com Onde disjunto?
14. TDD: se tdd:true, Steps red→green com asserção em prosa (respeitando tdd_integracao) — sem fonte do teste?
15. (fase-N) Desenho parece imitado do As Is / AGENTS — ou cheira a API inventada?

## Retornar (formato fixo)

**Escopo:** {skeleton | fase-N | cross}
**Resultado:** ✅ | ❌

**Crítico:** (bloqueia avanço da onda / planned — lista; ou "nenhum")
- …

**Melhoria:** (não bloqueia sozinha — lista; ou "nenhum")
- …

**Zero-context:** ok | falha | N/A — {task(s) e por quê}

**Evidência:** paths/seções citadas

Se ✅: uma frase ("Onda ok" / "Pronto para /sdd-05-review" se cross).
Se ❌: liste só o que o orquestrador deve corrigir (acionável, sem reescrever o plano inteiro).
```
