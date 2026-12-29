---
name: apex-match-rules
description: Descobre o que o sistema já faz do que uma história pede, liga cada comportamento da especificação ao caso de uso que o descreve e escreve o caso novo do que ainda não existe. Use quando o arquiteto perguntar o que já existe ou o que falta de uma história, ou quiser cruzá-la com o código. Sem história, use apex-extract-rules. Etapa 3 da história até o ITS, depois de apex-write-spec.
argument-hint: "[id da história] [pastas dos repositórios]"
---

# Cruzar a história com o sistema

Esta etapa responde, para cada comportamento da especificação, o que o sistema já faz. Quem lê o código é a skill `apex-extract-rules`, que não conhece a história. Aqui você faz as perguntas certas, recebe as respostas e as liga à história. A etapa seguinte parte dessas ligações para definir o que muda.

## 1. Transforme a especificação em perguntas

Leia `.spec/<id>/spec.md` e, em `.spec/<id>/understanding.md`, só "Conferir no código". A pasta fica fora do git e a busca do editor pode ignorá-la, então abra os arquivos pelo caminho.

Se a especificação ainda não existir, faça antes a etapa `apex-write-spec`.

Escreva uma pergunta sobre o sistema de hoje para cada comportamento, como "O que acontece quando o pedido é confirmado?". Inclua o que está em "O que não muda", porque é o que a mudança pode quebrar. **Pergunte o que o sistema faz, sem dizer o que a história quer.** Uma pergunta que já traz a resposta esperada costuma recebê-la de volta.

Veja em `.spec/context.md`, em "Sistemas" e "Ambientes", os repositórios que participam do fluxo e a branch de cada um.

## 2. Peça as regras

Acione `apex-extract-rules` uma vez, com todas as perguntas juntas. Se não conseguir pelo nome, abra [../apex-extract-rules/SKILL.md](../apex-extract-rules/SKILL.md). Informe:

- as perguntas
- os repositórios e a branch esperada de cada um
- os nomes de telas, tarefas, tabelas e classes que a história cita
- que é para gravar os casos, e o id da história, para o histórico deles

Se o repositório principal não estiver acessível, pare e peça o caminho.

## 3. Decida o destino de cada comportamento

| Resposta da extração | O que fazer |
| --- | --- |
| Existe | Ligue o caso à especificação, no passo 5 |
| Existe em parte | Ligue o que existe e escreva um caso novo com o que falta |
| Não existe | Escreva um caso novo |
| Não confirmado | Não crie caso. Registre o que faltou ver, nos passos 5 e 6 |

Um fluxo que existe e só precisa se comportar de outro jeito conta como "Existe". A diferença é assunto da próxima etapa.

Se o comportamento já estiver em um caso novo de outra história, não o altere: trate-o como dependência daquela história e registre em "O que vem de outras histórias", no entendimento.

## 4. Escreva os casos novos

Siga as [regras de gravação](../apex-extract-rules/references/write-use-case.md) e o [modelo](../apex-extract-rules/template/use-case.md) do catálogo. Ponha no topo o aviso de planejado, com o id da história, tanto no fluxo que não existe quanto no que existe em parte. Quem abrir o arquivo precisa ver logo que aquilo ainda é um plano.

- Tire os passos e as regras da especificação e, na tabela "Origem", cite os critérios no lugar do código.
- Em um fluxo que existe em parte, comece cada passo por `[novo]` ou `[já existe]`, com o link do caso que já existe no segundo.
- Se um passo necessário não estiver na especificação, marque-o como suposição.
- Em "Pontos de atenção", diga onde o caso se encaixa no que já existe, com arquivo e método, e os termos que a extração buscou para concluir que o fluxo não existe.
- Omita "Lido em" e "Falta ler", que a extração preenche depois da entrega.

Esta etapa só escreve casos novos. **Quem altera um caso que existe é a extração.** Não acrescente passo novo a ele: a diferença vai para a próxima etapa. Não escolha classe, tabela nem solução técnica, porque isso é do plano.

## 5. Ligue os casos à especificação

Em `.spec/<id>/spec.md`, logo abaixo do título de cada comportamento, acrescente uma linha com o link do caso: "**Caso de uso:** [UC-001 — Confirmar um pedido](<caminho>)". Se houver mais de um caso, ponha todos na mesma linha. Em "O que não muda", ponha o link no fim do item. É por esses links que a próxima etapa sabe o que ler.

Se um comportamento ficou como não confirmado, escreva no lugar do link: "**Caso de uso:** não confirmado, porque <o que faltou ver>".

Antes de seguir, confira se todo comportamento da especificação tem um caso ligado ou a marca de não confirmado e se os links abrem.

## 6. Devolva as respostas à história

Em `.spec/<id>/understanding.md`, atualize cada ponto de "Conferir no código" e acrescente o que ficou como não confirmado:

- **Respondido:** acrescente "Resposta: <o que o código faz>" e a origem.
- **Sem resposta ou não confirmado:** diga o que faltou ver e mova para "Assumido", com quem confirma, ou para "Impede de seguir", se nenhuma suposição for segura.

Se o código desmentir uma suposição, corrija o entendimento e a especificação no mesmo momento e diga isso na resposta. O que a história pede não muda por causa do código: essa diferença é assunto da próxima etapa.

## 7. Resposta

Se o `apex-plan-story` estiver conduzindo, não escreva esta resposta: volte a ele, com os avisos do item 4, e siga o fluxo. Senão, responda curto e claro, para quem não vai reler os arquivos, nesta ordem:

1. **Descoberta principal:** o que o sistema faz hoje que mais afeta a história, principalmente se contrariar a especificação ou uma suposição. Se o fluxo for novo, diga que não existe e onde ele se encaixa. Se nada contrariar, diga isso. Se uma suposição foi corrigida, diga qual.
2. **Perguntas:** só as que o código não puder responder e para as quais nenhuma suposição for segura, juntas, cada uma com a resposta recomendada. Omita se não houver.
3. **Próximo passo:** comece por "Nada impede de seguir" ou "Falta uma resposta para seguir", diga que a próxima etapa é `apex-define-delta` e onde os casos foram gravados. Cite um item não confirmado só se ele puder mudar a solução, com o que vale até alguém confirmar.
4. **Avisos:** só se a leitura foi em código atrasado, ou se o subagente não estava disponível e ela usou o modelo principal.

Não liste os casos nem as regras encontradas.
