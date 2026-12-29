---
name: apex-write-spec
description: Reescreve a história como especificação, com o comportamento esperado em regras que se possam testar. Use quando o arquiteto pedir a especificação ou os requisitos de uma história já entendida. Etapa 2 da história até o ITS, depois de apex-understand-story.
---

# Escrever a especificação

A especificação diz como o sistema deve se comportar depois da entrega, sem dizer como o código chega lá. A etapa seguinte a compara com as regras que existem hoje no sistema, e o que for diferente vira o trabalho a fazer. Se uma frase aqui aceitar duas leituras, a comparação sai errada.

## 1. Parta do entendimento

Leia `.spec/<id>/understanding.md`. A pasta fica fora do git e a busca do editor pode ignorá-la, então abra os arquivos pelo caminho. Se o arquiteto não disse o id, pergunte. O entendimento já separa o que é desta história, o que vem de outras, o que impede de seguir e o que foi assumido.

Não releia a história inteira. Volte a ela só para buscar um critério citado, pelo identificador, quando o entendimento não trouxer o detalhe necessário para escrever a regra. Se o entendimento ainda não existir, faça antes a etapa `apex-understand-story`.

O que está em "Assumido" vale até alguém corrigir, e o que está em "Conferir no código" vale até a etapa `apex-match-rules` responder. Se houver algo em "Impede de seguir", especifique o restante e deixe de fora só o comportamento travado, dizendo isso no lugar dele.

## 2. Descreva comportamentos

Agrupe por comportamento, com um nome que o usuário reconheceria, como "Emitir a OS". Esse nome identifica o comportamento nas próximas etapas, então deve ser único e não mudar.

Em cada comportamento, escreva regras completas: a condição, a ação e o resultado que se vê. Para cada uma, faça três perguntas:

- **Dá para testar?** "Deve preservar o funcionamento" não dá. "Um clique em Emitir gera as duas OS" dá.
- **E se der errado?** Falha, repetição, espera ou falta de permissão. Se a história não diz, registre a suposição. Não invente a regra.
- **É desta entrega?** Se outra história faz, descreva só o que se vê deste lado.

Use uma tabela quando a mesma regra varia por produto, perfil ou tipo. Casos concretos eliminam dúvida mais rápido que adjetivos.

Fale de telas, tarefas e dados que o usuário conhece. Classe, tabela, método e script ficam de fora: eles são decisões do plano, e escrevê-los aqui prende a solução antes de alguém olhar o código.

## 3. Grave a especificação

Grave em `.spec/<id>/spec.md`. Seja breve sem perder clareza: cada ponto aparece uma vez só, com o necessário para ser entendido. Omita a seção sem conteúdo.

A pasta `.spec/` fica na pasta de trabalho: a primeira pasta aberta ou, no terminal, aquela em que a sessão começou. Se ela for o repositório de um sistema, peça outra antes de gravar.

```markdown
# <id> — Especificação: <título curto>

<Uma ou duas frases: o que passa a ser possível e para quem.>

## <Nome do comportamento>

- <Quando condição e ação, o sistema faz isto e o resultado é este.> (<critérios>)
- <O que acontece se falhar.> (<critérios>)

## O que não muda

- <comportamento preservado, por extenso> (<critérios>)

## Suposições

- <o que foi assumido> — quem confirma: <papel, ou "código">. Afeta: <nome do comportamento>.
```

Escreva frases curtas e completas. O critério entre parênteses é só a origem: a frase precisa fazer sentido sem ele.

Antes de terminar, confira três coisas: todo item de "O que esta história entrega" e de "O que validar" que pertence a esta história virou regra; nenhuma regra contradiz outra; nenhuma suposição está escrita como fato.

## 4. Resposta

Se o `apex-plan-story` estiver conduzindo, não escreva esta resposta: volte a ele e siga o fluxo. Senão, responda curto e claro, para quem não vai reler os arquivos, nesta ordem:

1. **Decisão tomada:** a regra em que a história deixava duas leituras, qual foi escolhida e por quê. Omita se não houver.
2. **Perguntas:** só as que faltam para escrever um comportamento, juntas, cada uma com a resposta recomendada. Omita se não houver.
3. **Próximo passo:** comece por "Nada impede de seguir" ou "Falta uma resposta para seguir", diga qual é a próxima etapa e onde a especificação foi gravada.

Não liste as suposições, que ficam no arquivo. Não repita um ponto já respondido nem descreva o conteúdo do arquivo.

Quando uma regra for corrigida, atualize a especificação. Se a correção mudar o que foi entendido, atualize também `understanding.md`, para os dois não se contradizerem.
