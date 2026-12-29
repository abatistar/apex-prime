---
name: apex-define-delta
description: Compara a especificação com os casos de uso e grava só o que muda no sistema, com os efeitos colaterais. Use quando o arquiteto perguntar o que muda, o impacto ou o delta de uma história. Etapa 4 da história até o ITS, depois de apex-match-rules.
argument-hint: "[id da história]"
---

# Definir o que muda

Esta etapa compara o que a especificação pede com o que o sistema já faz e separa só a diferença. O ITS vai ser escrito a partir dela: o que faltar aqui o dev não vai fazer, e o que sobrar ele vai fazer à toa. Esta etapa não altera o código dos sistemas.

## 1. Reúna os dois lados

Leia só estes arquivos:

- **O que se pede:** `.spec/<id>/spec.md`
- **O que existe e o que é novo:** os casos de uso ligados na especificação
- **O que está pendente:** em `.spec/<id>/understanding.md`, só "Impede de seguir", "Assumido" e "Conferir no código"

A pasta `.spec/` fica fora do git e a busca do editor pode ignorá-la, então abra os arquivos pelo caminho.

Se a especificação ainda não existir, faça antes a etapa `apex-write-spec`. Se um comportamento dela não tiver caso de uso ligado nem estiver marcado como não confirmado, faça antes a etapa `apex-match-rules` só para ele.

O código já foi lido. Volte a ele só para tirar uma dúvida pontual que mude a comparação. Se um caso de uso que existe estiver errado, peça a correção à skill `apex-extract-rules`, com o caso e o trecho do código.

## 2. Compare regra por regra

Passe por todas as regras da especificação, inclusive "O que não muda", e classifique cada uma:

| Tipo | Quando usar |
| --- | --- |
| Já atende | O sistema já faz isso, e nada precisa mudar |
| Muda | O sistema faz de outro jeito |
| Novo | O sistema não faz. Um caso de uso novo entra inteiro aqui |
| Sai | O sistema faz, e a especificação pede para parar |
| Não confirmado | Não deu para saber se o sistema faz. Não vira mudança: vai para "Pendências" ou, se houver uma resposta segura, para "Assumido" |

Compare o detalhe, e não só o assunto. "Passar do limite" e "atingir o limite" são regras diferentes. Uma regra atendida só em parte é "Muda". Um recurso que existe, mas está desligado, sem uso ou restrito a um caso, não conta como "Já atende". Se a história depende de ligar algo, compare com ele ligado.

## 3. Procure o que a mudança atinge sem querer

Para cada item "Novo", "Muda" ou "Sai", veja nas regras de hoje:

- **Quem mais usa esta regra?** Outra tela, tarefa agendada ou integração muda junto. A especificação quer isso?
- **O que dependia do comportamento antigo?** Status, mensagem, relatório ou etapa seguinte que deixa de receber o que esperava.
- **O que acontece com o que já está em andamento?** Registros antigos, itens parados no meio do fluxo.
- **O que acontece ao ligar?** Uma configuração hoje desligada pode mudar mais do que a história pede.

Quando um efeito contrariar a especificação, inclua no delta o que evita o efeito, como "a importação continua sem validar o limite". Quando a especificação não disser nada, assuma o que preserva o comportamento atual e registre. Comportamento atual é o que acontece hoje em produção, e não o que um código desligado faria se fosse ligado. Um efeito que impede algo que hoje funciona não fica só em "Cuidado": vira uma mudança que o evita ou uma pergunta ao arquiteto em "Pendências".

Um comportamento estranho que já existe e não atrapalha a história fica fora do delta. Cite-o em "Fora desta entrega", para o arquiteto decidir.

## 4. Grave o delta

Grave em `.spec/<id>/delta.md`. Seja breve sem perder clareza: cada ponto aparece uma vez só, com o necessário para ser entendido. Omita a seção sem conteúdo.

A pasta `.spec/` fica na pasta de trabalho: a primeira pasta aberta ou, no terminal, aquela em que a sessão começou. Se ela for o repositório de um sistema, peça outra antes de gravar.

```markdown
# <id> — O que muda: <título curto>

<Uma ou duas frases com o tamanho real da mudança.>

## Mudanças

### 1. <O que passa a acontecer> — <novo | muda | sai>

- **Hoje:** <comportamento atual>
- **Depois:** <comportamento esperado> (<critérios>)
- **Caso de uso:** <UC-NNN, com os passos, extensões e regras atingidos, como "UC-001, passo 3 e RN-2">
- **Onde:** <sistema, `arquivo` e método do ponto atual, ou o ponto de encaixe do que é novo>
- **Cuidado:** <o que esta mudança atinge e precisa ser evitado ou tratado>
- **Depende de:** <mudança anterior ou outra entrega>
- **No ITS:** <preenchido pela etapa apex-write-its, como "D1 e D2, em U1 e U3">

## Já atende

- <regra da especificação que o sistema já cumpre> (<critérios>)

## O que não muda

- <comportamento que a mudança pode quebrar e precisa continuar igual, sem repetir "Já atende"> (<critérios>)

## Pendências

- <pergunta ou ponto não confirmado> — afeta: mudança <número>. Quem responde: <papel>. Recomendação: <resposta sugerida>. <Quando houver: Resposta: <o que ficou decidido>, por <nome> em <data>.>

## Assumido

- <suposição que afeta uma mudança> — quem confirma: <papel>. Afeta: mudança <número>.

## Fora desta entrega

- <problema existente que apareceu na comparação, e o efeito>
```

Ordene as mudanças na sequência em que podem ser feitas, com a dependência antes de quem depende. Se houver mais de um sistema, agrupe por sistema.

Diga o que muda e onde, mas não como implementar: classe nova, tabela e desenho técnico são decisões da próxima etapa. Se houver mais de um caminho com efeito diferente para o negócio, isso é uma pergunta ou uma suposição, e não um detalhe técnico.

Se a comparação desmentir uma suposição ou mostrar uma lacuna, corrija o entendimento e a especificação no mesmo momento e diga isso na resposta. O que a história pede não muda por causa do código: essa diferença é uma mudança do delta.

Traga para "Pendências" o que a especificação marca como não confirmado e tudo o que está em "Impede de seguir" no entendimento e ainda não tem resposta. Nenhuma pendência some entre um arquivo e outro: ela é respondida ou continua registrada.

Uma pendência aberta impede a próxima etapa, porque o ITS só é escrito com tudo decidido. Por isso, só fica ali o que muda o plano e depende de uma pessoa. O que o código responde, confira agora. O que tem uma resposta segura e barata de corrigir vai para "Assumido", mesmo que a especificação o marque como não confirmado.

Se a especificação ou um caso de uso for corrigido, grave o delta por último, porque a data dele mostra que está em dia.

Antes de terminar, confira se todo critério de aceite aparece em "Mudanças", "Já atende", "O que não muda", "Pendências" ou "Assumido", ou se pertence a outra história.

Não altere os casos de uso por causa do delta: eles continuam descrevendo o sistema de hoje até a entrega. A exceção é a leitura errada do código, que a `apex-extract-rules` corrige.

## 5. Resposta

Se o `apex-plan-story` estiver conduzindo, não escreva esta resposta: volte a ele e siga o fluxo. Senão, responda curto e claro, para quem não vai reler os arquivos, nesta ordem:

1. **Tamanho real:** quantas mudanças são, em que sistemas, e o que já está pronto.
2. **Risco principal:** o que a mudança atingiria sem querer e como o delta evita isso. Omita se não houver.
3. **Perguntas:** todas as pendências abertas, juntas, cada uma com a resposta recomendada e o que muda conforme a resposta. Omita se não houver.
4. **Próximo passo:** comece por "Nada impede de seguir" ou "Falta uma resposta para seguir", diga que a próxima etapa é `apex-write-its` e onde o delta foi gravado.

Não liste as mudanças, que ficam no arquivo. Quando uma pendência for respondida, grave a resposta no item e ajuste a mudança que ela afeta. Quando uma mudança for corrigida, atualize o delta e, se a regra pedida mudou, também a especificação.
