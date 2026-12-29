---
name: apex-write-its
description: Planeja a implementação e escreve o ITS, o plano que o dev segue para implementar uma mudança. Use quando o arquiteto pedir o ITS, o plano ou o passo a passo de uma história que já tem o delta, ou quiser corrigir um ITS. Etapa 5 da história até o ITS, depois de apex-define-delta.
argument-hint: "[id da história]"
---

# Escrever o ITS

O ITS é o plano de uma mudança específica, e quem o recebe é o dev ou uma IA que vai implementar. Ele deu certo quando os dois chegam ao mesmo resultado com o mesmo texto, sem perguntar ao arquiteto. Quem executa não viu a história, a análise nem esta conversa. Esta etapa não altera o código dos sistemas.

**O ITS trata só do plano.** Ambiente, esteira, implantação, aprovação e entregas de outras equipes ficam com o arquiteto e não entram.

## 1. Reúna o que precisa

Leia `.spec/<id>/delta.md` e os casos de uso citados nele. Volte a `spec.md` só para conferir um resultado esperado. Se existir, veja também `.spec/context.md`, com as decisões de arquitetura e o que foi combinado entre histórias da mesma demanda. A pasta `.spec/` fica fora do git e a busca do editor pode ignorá-la, então abra os arquivos pelo caminho.

Se o delta ainda não existir, ou se a especificação ou um caso de uso citado for mais novo que ele e a diferença o afetar, faça antes a etapa `apex-define-delta`.

**Não escreva o ITS com pendência aberta.** Pendência aberta é todo item de "Pendências", no delta, sem "Resposta". Tente responder no código. O que sobrar, leve ao arquiteto em uma mensagem só, cada pergunta com a sua recomendação e o que muda conforme a resposta, e pare. Ele pode responder, aceitar a recomendação ou tirar o item desta mudança. Grave no delta antes de seguir:

- **Respondida ou aceita:** acrescente ao item "Resposta: <o que ficou decidido>, por <nome> em <data>" e ajuste a mudança que ela afeta.
- **Retirada:** passe o item e a mudança que depende dele para "Fora desta entrega".

## 2. Leia os pontos que vão mudar

Se o repositório ainda não foi conferido nesta conversa, siga antes [../apex-extract-rules/references/check-branch.md](../apex-extract-rules/references/check-branch.md). A branch esperada é a que está em "Ambientes", no `.spec/context.md`.

Abra os arquivos citados em "Onde", só nos trechos que serão alterados. Aqui a leitura é direta, sem subagente, porque o ITS precisa do ponto exato. Para cada mudança, descubra:

- o caminho do arquivo, o método e o trecho vizinho que serve de referência
- quem mais chama o método que vai mudar
- como o sistema já resolve algo parecido, para seguir o mesmo jeito
- se já existem testes do trecho, como são feitos e com que comando rodam
- a ordem das alterações, quando há script de banco, configuração ou mais de um sistema
- quando a mudança toca banco, contrato entre serviços ou processamento assíncrono: se a versão antiga e a nova precisam funcionar ao mesmo tempo

Se o código desmentir o delta, corrija o delta antes de escrever.

## 3. Decida a solução

Escolha a solução mais simples que atende ao delta, segue o padrão existente e altera menos código compartilhado. Decida você: quem executa não deve encontrar "avaliar", "se necessário" nem duas opções.

Leve uma escolha ao arquiteto só quando os caminhos tiverem consequências diferentes para o negócio, para outra entrega ou para a operação, e ele ainda não tiver decidido. Ela é uma pendência: registre-a no delta e trate-a como no passo 1, antes de escrever.

Divida o trabalho em unidades, na ordem de execução:

- Cada unidade altera um sistema só, tem um resultado que se possa conferir e deixa o sistema funcionando ao terminar. O que liga o comportamento novo, como uma configuração, fica por último.
- Mudanças feitas no mesmo ponto ficam na mesma unidade, para uma não apagar o código da outra.
- Todo D tem uma unidade que o completa e leva o teste dele. Se outra unidade só abre caminho, como um script de banco, ela diz "prepara D1".

## 4. Escreva uma vez

A pasta `.spec/` fica na pasta de trabalho: a primeira pasta aberta ou, no terminal, aquela em que a sessão começou. Se ela for o repositório de um sistema, peça outra antes de gravar.

Anote primeiro, em "No ITS" de cada mudança do delta, os D e as unidades que a atendem. Depois, leia [template/its.md](template/its.md) e grave em `.spec/<id>/implementation-plan.md`. O ITS é sempre gravado depois do delta, porque a data dele mostra que está em dia. Escreva a "Descrição" por último, com o plano fechado.

Três perguntas decidem o que entra:

1. **Sem isto, alguém teria que adivinhar?** Entra: caminho, ponto exato, nome, valor, mensagem de tela.
2. **Isto ajuda a entender o motivo?** Entra, em uma ou duas frases. Quem entende o motivo decide bem quando algo sai diferente.
3. **Já foi dito ou não muda o que se faz?** Sai.

**Em "O que muda":**

- **Só entra o que muda.** O que o delta classifica como "Já atende" fica no delta.
- **Cada D é uma exigência inteira, que se possa testar:** condição, resposta do sistema e resultado que se vê. Uma mudança do delta pode virar mais de um D. A numeração é contínua no documento.
- **Sem nomes de código.** Quem liga a exigência ao código é o plano. A exceção é a história técnica, em que o D é o resultado técnico com a checagem que o prova.
- **"O que não muda" é um parágrafo informativo**, sem lista nem numeração. Se preservar algo exigir código, isso é uma mudança e vira um D.

**No plano:**

- **"Arquivos" é a lista completa.** Diga o que cada arquivo passa a fazer e o que precisa valer. O que é visto de fora da unidade, como assinatura, mensagem, evento ou formato de dados, leva o nome e o valor exatos.
- **Mostre código só quando a forma exata importa**, como uma condição de limite ou um script de banco. O resto fica para a execução.
- **Ponha o cuidado no arquivo em que ele mora, com o motivo.** Sem o motivo, quem executa pode simplificar a regra errada.
- **Decisão que vale para uma unidade só fica no texto dela.** "Decisões técnicas" é para as que valem para várias.
- **Se a unidade usa algo que outra história entrega**, descreva o contrato: nome, formato e o que esperar dele. Se o contrato não for conhecido, é uma pendência.
- **Os testes provam só o que este ITS implementa.** Use teste automatizado se o sistema já tiver testes. Se não tiver, escreva um roteiro manual, com dado, ação e resultado que se vê, e não invente uma estrutura de testes.
- **"Verificação" usa um comando que o repositório já tem**, ou uma ação com o resultado esperado. Não deduza comando.

**Fale por extenso.** Códigos da análise, como CA03, RN-2 e UC-001, não aparecem. Só valem os que o próprio ITS define: D, DT e U. Ele também não cita o Apex, a `.spec/`, o delta nem o catálogo de casos de uso, porque quem executa recebe só este arquivo. Suposição fica no delta. Nunca grave senha, token ou usuário pessoal.

**O ITS é lido a frio.** Quem executa só tem este texto e o código dos sistemas que vai alterar. Cite o caminho de um arquivo só quando a unidade o cria ou altera. O que vier de um script, um documento, uma história ou outro ITS entra transcrito, por inteiro: SQL, colunas, formatos, permissões. Nunca mande consultar a origem.

Mantenha os títulos e a ordem do modelo, para todo ITS ser lido do mesmo jeito, e omita a seção sem conteúdo. Se o texto ficar longo, veja primeiro o que se repete: a exigência aparece por extenso só no D, e o resto a cita pelo número.

Com mais de um sistema, continua sendo um ITS só: ordene as unidades por dependência e ponha em "Decisões técnicas" o que um sistema envia ao outro, com nomes e formatos.

## 5. Confira

Faça a conferência na releitura do arquivo, e não reescrevendo. Se ela mudar o delta, grave o ITS de novo depois dele:

- Toda mudança do delta virou pelo menos um D, e nenhum D está fora do delta.
- Todo D tem uma unidade que o completa e um teste que o prova.
- Todo cuidado do delta foi tratado em um arquivo, em "O que não muda" ou em "Fora de escopo".
- Todo caminho, método e nome citado existe no código, ou está marcado como "criar".
- Cada unidade pode ser feita com o que as anteriores deixaram pronto.
- Não sobrou pendência, "a confirmar" nem escolha em aberto.
- Nenhum trecho manda buscar informação fora do ITS. Procure pelo sentido, e não só por caminhos: "conforme a história" e "as permissões verificadas na PED-117" também mandam.

Depois, em todo ITS novo, entregue ao subagente `apex-its-reader` só o caminho do arquivo. Se um ITS for dividido, faça isso com cada parte. Ele lê como quem vai implementar, diz o que faria em cada unidade e aponta onde teria que adivinhar. Compare "O que eu faria" com a mudança do delta que cada unidade atende: se forem diferentes, o texto enganou o leitor, mesmo que ele não tenha apontado nada. Corrija os trechos que procedem, sem reescrever o resto e sem uma segunda rodada. Se o subagente não estiver disponível, pule esta leitura e avise na resposta.

## 6. Resposta

Se o `apex-plan-story` estiver conduzindo, não escreva esta resposta: volte a ele, que responde no fim do fluxo. Senão, responda curto e claro, para quem não vai reler os arquivos, nesta ordem:

1. **Solução:** o caminho escolhido e por quê, em uma ou duas frases.
2. **O que revisar com atenção:** a unidade em que um erro custaria mais.
3. **Arquivo:** onde o ITS foi gravado.
4. **Revisão que não aconteceu:** só se a leitura do `apex-its-reader` era necessária e foi pulada.

Não resuma as unidades. Se o trabalho parou em uma pendência, responda só com as perguntas, como no passo 1.

Se o arquiteto corrigir a solução, atualize o delta e depois o ITS. Se a correção servir para outras histórias, grave-a também em `.spec/context.md`, no formato de [../apex-plan-story/references/context-file.md](../apex-plan-story/references/context-file.md).
