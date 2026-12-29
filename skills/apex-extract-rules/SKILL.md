---
name: apex-extract-rules
description: Extrai do código as regras que um sistema segue hoje, com arquivo e método de cada uma, e as grava como casos de uso. Use quando perguntarem como um sistema se comporta, ou pedirem as regras ou os casos de uso de um fluxo que já existe.
argument-hint: "[pergunta ou fluxo] [pastas dos repositórios]"
---

# Extrair as regras do código

Esta skill descreve o que o sistema faz hoje. Ela recebe perguntas e repositórios, lê o código e devolve as regras encontradas. Funciona do mesmo jeito sozinha ou chamada por outro fluxo, e quem pediu decide o que fazer com a resposta. Outros trabalhos partem dela, então uma regra errada aqui se espalha.

**Só o código define uma regra.** Se quem pediu contar o que pretende mudar, use isso para saber onde procurar, e nunca para completar o que o código não mostra.

## 1. Defina o que procurar

Você precisa de três coisas:

- **As perguntas ou o fluxo.** Transforme um pedido aberto em perguntas sobre o sistema de hoje, como "O que acontece quando o pedido é confirmado?".
- **Os repositórios que participam**, como tela, BFF e serviço. Use os informados ou procure entre as pastas abertas. Se o principal não estiver acessível, pare e peça o caminho. Se faltar outro, siga e registre o que não deu para ver.
- **Se é para gravar.** Uma pergunta sobre o sistema é respondida sem gravar nada, com as regras, a origem de cada uma e o que ficou sem confirmar. Se valer a pena documentar, ofereça em uma frase. Grave quando pedirem documentação ou casos de uso, ou quando outro fluxo pedir.

O catálogo fica em `docs/use-cases/`, na pasta de trabalho: a primeira pasta aberta ou, no terminal, aquela em que a sessão começou. Um caso pode atravessar vários repositórios e continua sendo um arquivo só. **Os repositórios dos sistemas são só para leitura.** Se a pasta de trabalho for o repositório de um sistema, não grave nela: peça outra.

## 2. Confira se o código está atualizado

Siga [references/check-branch.md](references/check-branch.md) para cada repositório que ainda não foi conferido nesta conversa.

## 3. Aproveite os casos que já existem

Procure o assunto no índice `docs/use-cases/README.md`, se existir, ou pelos nomes dos arquivos. Veja primeiro se o caso traz no topo o aviso de planejado. Sem ele, o caso existe. Um caso antigo traz a situação em uma linha própria:

- **Existe:** para cada repositório citado, compare o commit de "Lido em", na seção "Origem", com o atual, só nas classes e nos arquivos da tabela dessa seção, com `git -C <repositório> diff --stat <commit> -- '*PedidoService.*' '*PedidoRepository.*'`. Sem diferença, use o caso como está. Com diferença, releia só o que mudou, atualize o caso, o histórico e "Lido em". Em um caso antigo, o commit está no histórico, e os arquivos, no próprio texto, com o caminho: use-o sem o nome do repositório. Sem commit registrado, confira só as regras que respondem às perguntas.
- **Existe, com "Falta ler":** use o que está lá e leia só o que falta para responder. Depois, atualize "Lido em" e "Falta ler".
- **Planejado** (em um caso antigo, situação "novo" ou "existe em parte"): é plano, e não regra em vigor. Procure o fluxo no código. Se já foi entregue, corrija o que ficou diferente do plano, troque a origem de cada passo e regra pelo código, preencha "Lido em", tire o aviso do topo e as marcas `[novo]` e `[já existe]` e atualize o índice. Se não foi, não altere o arquivo, que pertence a quem planejou, e diga na resposta que aquilo ainda é plano.

**Um caso em outro formato continua no formato dele.** Altere só o que a leitura mostrou diferente e preserve metadados, evidências, classificação, questões abertas e diagramas. Um conflito registrado só sai quando alguém com autoridade decidir: o código mostra o que o sistema faz, e não quem está certo.

**Se alguém apontar um caso errado**, abra o trecho do código, confirme e corrija só aquilo.

## 4. Localize o fluxo

Para cada pergunta, faça uma busca curta pelos nomes de tela, tarefa, tabela e mensagem, e por sinônimos do negócio. Não abra arquivos inteiros. Classifique:

| O fluxo | Quando | O que fazer |
| --- | --- | --- |
| Existe | O código foi encontrado | Leia, nos passos 5 a 7 |
| Existe em parte | Parte foi encontrada, e o resto se encaixa em "não existe" | Leia a parte que existe e diga o que falta |
| Não existe | Todos os repositórios do fluxo foram buscados, e o ponto onde ele estaria foi aberto e não o tem | Não crie caso. Devolva o ponto onde ele se encaixaria, com arquivo e método, e os termos buscados |
| Não confirmado | Falta um repositório, uma procedure, uma configuração ou uma integração que poderia conter o fluxo | Não crie caso. Devolva o que faltou ver e quem pode responder |

Não encontrar não prova que não existe. Na dúvida entre os dois últimos, use "não confirmado".

Quando o fluxo não existe, a leitura se limita ao ponto de encaixe: a tela, o serviço ou os dados que ele usaria.

## 5. Leia o código

Se a resposta estiver em um ou dois arquivos já conhecidos, leia direto. Caso contrário, delegue ao subagente `apex-code-explorer`, que lê muito com um modelo mais barato e devolve só o que achou. Faça uma delegação por repositório, com todas as perguntas juntas, porque cada delegação recomeça a leitura do zero.

O subagente não vê esta conversa. Envie a ele:

- a pasta do repositório
- as perguntas
- os nomes já conhecidos de telas, tarefas, tabelas e classes
- os arquivos e métodos que a busca do passo 4 já achou, para ele começar por ali
- o que já está nos casos de uso e não precisa ser procurado

Se o subagente não estiver disponível, faça a leitura aqui, seguindo o mesmo caminho: comece por buscas e abra só os trechos necessários.

## 6. Confira o que decide

Abra os trechos que sustentam as regras mais importantes para as perguntas e as que parecem estranhas. Não refaça a exploração inteira nem reabra o que você mesmo já leu. Confira:

- **O código diz isso mesmo?** Vale a condição escrita, não o nome do método nem o comentário.
- **E se falhar?** Em cada chamada a banco, integração ou outra etapa, abra o tratamento de erro: ele interrompe o fluxo, só registra um aviso ou ignora? Etapas do mesmo fluxo podem tratar de jeitos diferentes.
- **Alguém chama?** Código sem chamador não é regra em vigor.
- **Há outro caminho?** Tela, tarefa agendada, integração e banco podem chegar ao mesmo ponto com regras diferentes.
- **Depende de configuração?** O valor no repositório pode não ser o de produção.

Se um trecho desmentir o subagente, corrija a regra e desconfie das outras que vieram da mesma leitura.

## 7. Grave os casos, se for para gravar

Leia [references/write-use-case.md](references/write-use-case.md) e [template/use-case.md](template/use-case.md) e grave os casos. Se o pedido for só uma pergunta, pule este passo sem abrir esses arquivos.

## 8. Devolva o que achou

Na resposta e nos casos gravados:

- **Descreva o que o código faz**, sem propor mudança.
- **Cite arquivo e método**, e não número de linha, que muda a cada entrega. O caminho começa pelo nome do repositório, como `loja-pedidos/src/...`. No caso gravado, basta `Classe.método`.
- **O que o código não mostra** é "não confirmado". Nunca complete a regra com o que seria esperado.
- **Nunca copie senha, token ou dado pessoal:** cite só o nome da configuração.

Não altere nada nos repositórios e não faça commit.

**Se outro fluxo pediu**, entregue a ele, para cada pergunta, sem escrever ao arquiteto:

- o resultado: existe, existe em parte, não existe ou não confirmado
- as regras que respondem, com a origem ou o link do caso
- o ponto de encaixe, se não existe, ou o que faltou ver, se não foi confirmado
- se a leitura foi em código atrasado ou sem o subagente

Depois, volte ao ponto em que ele parou.

**Se o arquiteto pediu**, responda curto e claro, para quem não vai reler os arquivos, nesta ordem:

1. **Resposta:** o que o sistema faz hoje, começando pelo que mais surpreende ou contraria o que ele supôs.
2. **Sem confirmar:** só o que puder mudar a conclusão, e quem pode responder. Omita se não houver.
3. **Arquivos:** os casos gravados, se houver.
4. **Avisos:** só se a leitura foi em código atrasado, ou se o subagente não estava disponível e ela usou o modelo principal.

Não liste todas as regras encontradas. Quando uma regra for corrigida, atualize o caso.
