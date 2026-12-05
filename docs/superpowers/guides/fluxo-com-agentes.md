# Fluxo com agentes: como funciona no VS Code

Este guia mostra, passo a passo, como uma fase do Ask Vitor v2 sai do papel com o Claude Code dentro do VS Code. A tabela resumida está na seção "How we develop" do [plano](../plans/2026-12-03-ask-vitor-v2-phased-plan.md). Aqui está o mesmo fluxo explicado do ponto de vista de quem está sentado na frente do editor.

## A ideia em uma frase

Uma sessão principal, o **orquestrador**, quebra a fase em tarefas pequenas e entrega cada tarefa a um **subagente novo**. Outros subagentes, que **não viram como o trabalho foi feito**, revisam o resultado. Você só aparece em três momentos:

1. aprovar o plano;
2. revisar o PR;
3. dar o merge.

```
 VOCÊ                    SESSÃO PRINCIPAL (orquestrador)            SUBAGENTES (contexto limpo)
  │                                 │
  │ "começa a fase 1"               │
  ├────────────────────────────────►│ writing-plans
  │                                 │   └─► plano detalhado em docs/superpowers/plans/
  │◄──── PR com o plano ────────────┤
  │ comenta no GitHub, aprova       │
  ├────────────────────────────────►│ subagent-driven-development
  │                                 │   para cada tarefa:
  │                                 │   ├─► implementador ── teste falha → código → teste passa → commit
  │                                 │   ├─► revisor de spec ── "isso bate com o plano?"
  │                                 │   ├─► revisor de qualidade ── "esse diff tem bug?"
  │                                 │   └─► (achou problema? volta pro implementador)
  │                                 │ verifier ── roda make check + eval, cola a saída
  │                                 │ /code-review + office-auditor no PR inteiro
  │◄──── PR pronto, CI verde ───────┤
  │ revisa no GitHub, merge         │
```

## Por que funciona

- **Contexto limpo.** O implementador de cada tarefa começa do zero. Ele não carrega o lixo das tarefas anteriores, e a qualidade do modelo cai quando o contexto enche.
- **Revisor independente.** O revisor recebe só o plano e o diff, nunca o resumo de quem implementou. Revisor que recebe a conclusão pronta tende a concordar com ela. A Anthropic chama isso de padrão *evaluator-optimizer*: um gera, outro avalia, e o ciclo repete até passar.
- **Critério objetivo.** Testes (TDD) e o eval suite dizem "passou" ou "não passou" sem depender de opinião. Neste projeto, o próprio eval com juiz LLM no CI é o avaliador final.

## Como fica na tela do VS Code

### O que você precisa

| Peça | Para quê |
|---|---|
| Extensão **Claude Code** | O painel de chat com o Claude, dentro do VS Code |
| Extensão **GitHub Pull Requests** | Ler e comentar PRs sem sair do editor |
| Plugin **superpowers** (já instalado) | As skills `writing-plans`, `subagent-driven-development`, `test-driven-development` etc. |
| Terminal integrado | `make check`, `make eval`, `git` |

### Passo a passo de uma fase

**1. Pedir o plano da fase.** No painel do Claude Code, escreva algo como:

> Começa a fase 1 do plano. Usa writing-plans para detalhar as tarefas.

O Claude lê o código como está hoje e escreve `docs/superpowers/plans/2026-12-xx-phase-1.md`. O arquivo abre no editor. Use `Ctrl+Shift+V` para ver o Markdown renderizado.

**2. Revisar o plano, a parte sua.** O Claude abre um PR só com o plano. Você pode revisar de dois jeitos:

- **No GitHub (navegador):** abra a aba *Files changed* e comente direto nas linhas.
- **No VS Code:** na barra lateral do GitHub Pull Requests, abra o PR, clique no arquivo e use o `+` na margem para comentar uma linha.

Depois volte ao chat:

> Responde aos comentários do PR.

**3. Executar.** Quando o plano estiver aprovado, escreva:

> Executa o plano com subagent-driven-development.

No painel, cada subagente aparece como um bloco próprio no chat, por exemplo "Implementer: tarefa 3" e depois "Spec reviewer: tarefa 3". Dá para expandir o bloco e ver o que ele fez. Você não precisa acompanhar; pode fechar o painel e voltar depois.

O que acontece por baixo, para cada tarefa:

1. O implementador escreve o teste e roda, e o teste **falha**, como esperado.
2. Ele escreve o código mínimo, roda de novo, e o teste **passa**.
3. Faz um commit.
4. O revisor de spec compara o resultado com o plano.
5. O revisor de qualidade lê só o diff.
6. Se algum revisor achar problema, um implementador novo recebe a lista e corrige. Se falhar duas vezes, o Claude para e te pergunta.

Você vê os commits aparecendo na aba **Source Control** (`Ctrl+Shift+G`), um por tarefa.

**4. Verificação final.** O subagente `verifier` roda `make check` e o eval e cola a saída real no PR. Depois a sessão principal roda `/code-review` e o `office-auditor` no PR inteiro e corrige o que for achado *antes* de você ver.

**5. Revisar o PR e dar o merge, a parte sua.** O PR chega com o CI verde, a tabela do eval comentada pelo GitHub Actions (a partir da fase 4) e a descrição dizendo o que mudou, como foi provado e como desfazer. Você revisa no GitHub ou no VS Code e dá o merge.

## Quanto disso é automático

| Momento | Quem faz | Você precisa estar lá? |
|---|---|---|
| Escrever o plano da fase | Claude | Não |
| Aprovar o plano | **Você** | Sim |
| Implementar, revisar e corrigir cada tarefa | Subagentes | Não |
| Rodar testes, eval e revisão do PR | Subagentes + CI | Não |
| Revisar o PR e dar o merge | **Você** | Sim |

## Variações que você vai ver por aí

- **Duas sessões lado a lado** (writer/reviewer). Em vez de subagentes, você abre duas sessões do Claude Code: uma escreve e a outra revisa. É o mesmo princípio, só que mais manual. A documentação de boas práticas do Claude Code sugere isso.
- **Várias sessões em paralelo, cada uma num git worktree.** Quem criou o Claude Code trabalha assim. Aqui serve para as fases 6 e 7, que não dependem uma da outra.
- **Orchestrator-workers.** É o nome que a Anthropic dá a "um agente divide e outros executam". O `subagent-driven-development` é uma aplicação disso com revisores no meio.

## Para ler

- Anthropic, [Building effective agents](https://www.anthropic.com/research/building-effective-agents): os padrões *orchestrator-workers* e *evaluator-optimizer*.
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices): contexto limpo e um Claude que escreve enquanto outro revisa.
- InfoQ, [Claude Code creator workflow](https://infoq.com/news/2026/01/claude-code-creator-workflow/): várias instâncias em paralelo, cada uma no seu worktree.
