---
name: apex-understand-story
description: Lê uma história, funcional ou técnica, e grava o entendimento com objetivo, tamanho real, dependências, suposições e o que validar. Use quando o arquiteto pedir só para entender, analisar ou mastigar uma história, sem planejar a entrega. Etapa 1 da história até o ITS.
---

# Entender a história

Esta etapa lê a história, conclui o que ela pede e encontra o que pode dar errado antes de alguém escrever a especificação. O resultado é um arquivo de entendimento, que as próximas etapas usam no lugar da história.

## 1. Defina o id e leia uma vez

A história pode vir em um arquivo ou colada na conversa. Se não vier de nenhum jeito, peça-a e pare.

A pasta `.spec/` fica na pasta de trabalho: a primeira pasta aberta ou, no terminal, aquela em que a sessão começou. Se ela for o repositório de um sistema, peça outra antes de gravar.

**Antes de ler tudo ou criar qualquer pasta, defina o id.** Procure-o na conversa, no nome do arquivo e no começo da história. Se estiver claro, use-o sem perguntar e avise em uma frase que vai gravar em `.spec/<id>/`. Pergunte só se não achar nenhum ou se houver mais de um para esta história. Os ids de outras histórias citadas no texto não contam.

Leia então a história inteira, uma única vez, e tome nota do que for usar. Histórias longas repetem o mesmo ponto em regras, escopo e critérios: junte as repetições e guarde só o identificador do critério, como CA07.

Procure também o que já se sabe:

- `.spec/context.md`: sistemas, decisões anteriores e o que foi combinado entre histórias da mesma demanda
- `.spec/<id>/` das histórias vizinhas citadas
- `docs/use-cases/`: catálogo de casos de uso já escritos

A pasta `.spec/` fica fora do git e a busca do editor pode ignorá-la, então abra os arquivos pelo caminho. Leia só o que tiver relação com a história e, se nada disso existir, siga sem comentar. Não explore o código aqui, porque a etapa `apex-match-rules` faz isso. Uma busca pontual para responder a uma dúvida específica é aceitável.

## 2. Pense como quem vai ter que entregar

- **Objetivo:** que problema some quando isto estiver pronto, e para quem?
- **Tamanho real:** o que precisa ser feito nesta história e o que ela só descreve, mas pertence a outra? Demandas são quebradas e feitas em paralelo, então separar isso costuma ser a descoberta mais útil.
- **Contradições:** dois trechos pedem coisas diferentes? Um critério exige algo que o escopo exclui?
- **Lacunas:** o que acontece na falha, na repetição, com dados antigos, sem permissão, enquanto só uma parte está em produção?
- **Solução disfarçada de requisito:** a história manda alterar classe ou tabela? Registre como pista a conferir no código, não como verdade.
- **Validação:** cada critério tem um resultado que se possa observar? Quais dependem de outra história para serem testados?

Inclua só o que muda a solução ou o teste. Uma lista longa de dúvidas pequenas esconde a que importa.

## 3. Tente responder antes de perguntar

Para cada ponto em aberto, procure a resposta na história e nos arquivos do passo 1. Depois decida:

| Situação | O que fazer |
| --- | --- |
| Encontrou a resposta | Use e cite a fonte |
| O código pode responder, como quem executa, como se calcula ou o que a tela mostra | Registre em "Conferir no código", com o que vale até lá, e siga |
| Só uma pessoa sabe, há uma resposta razoável, e errar custa só corrigir um trecho | Assuma, registre em "Assumido" e siga |
| Só uma pessoa sabe, nenhuma resposta é segura, e errar joga fora a especificação | Registre em "Impede de seguir" e pergunte, com a sua recomendação |

O último caso é raro. Dependência de outra história, detalhe de erro e responsável não definido não impedem de seguir. Na dúvida, assuma. Se o ponto afeta só um comportamento, os outros seguem.

Atribua um ponto a uma pessoa só quando esses arquivos e o código não puderem responder, como em uma regra de negócio nova. Cada ponto fica em um único lugar do arquivo.

Nunca apresente uma suposição como fato. Regra de negócio sem fonte é sempre suposição.

A suposição também não pode contrariar a história. Se ela descreve um comportamento ruim, assuma que ele vai acontecer e leve a correção ao arquiteto como recomendação. Supor que outra história vai corrigir esconde o problema de quem lê o arquivo depois.

## 4. Grave o entendimento

Grave em `.spec/<id>/understanding.md`. As próximas etapas leem este arquivo no lugar da história, e é isso que mantém o custo baixo. Por isso, ele precisa bastar sozinho. Seja breve sem perder clareza: cada ponto aparece uma vez só, com o necessário para ser entendido. Omita a seção que não tiver conteúdo.

```markdown
# <id> — <título curto>

<Uma ou duas frases: o que muda e para quem.>

## O que esta história entrega

- <resultado, em linguagem de negócio> (<critérios>)

## O que continua igual

- <comportamento que a história manda preservar> (<critérios>)

## O que vem de outras histórias

- <história>: <o que traz> — <o que trava aqui se ela atrasar>

## Impede de seguir

- <pergunta> — recomendação: <resposta sugerida>. Quem responde: <papel>. Trava: <o que não dá para especificar sem isso>.

## Assumido

| Ponto | Vale até alguém corrigir | Quem confirma | Se for diferente |
| --- | --- | --- | --- |

## O que validar

- <situação e resultado observável, juntando critérios que se testam juntos> (<critérios>)

## Conferir no código

- <pergunta, com o nome exato da tarefa, tela, tabela ou classe citada> — até lá, vale: <suposição, se houver>
```

Escreva por extenso, em frases curtas. Um identificador sempre acompanha o assunto: "emissão de duas OS com um clique (CA07)", nunca "CA07" sozinho.

Antes de terminar, confira se todo critério de aceite aparece em alguma seção. O que ficou de fora por pertencer a outra história entra em "O que vem de outras histórias".

## 5. Resposta

Se o `apex-plan-story` estiver conduzindo, não escreva esta resposta: volte a ele e siga o fluxo. Senão, responda curto e claro, para quem não vai reler os arquivos, nesta ordem:

1. **Conclusão:** o objetivo da história e o tamanho real do trabalho.
2. **Problema principal:** o ponto que mais ameaça a entrega, o efeito dele e a saída recomendada. Omita se não houver.
3. **Perguntas:** só as que impedem de seguir, juntas, cada uma com a resposta recomendada e o que ela trava. Omita se nada impedir.
4. **Próximo passo:** comece por "Nada impede de seguir" ou "Falta uma resposta para seguir", diga qual é a próxima etapa e onde o entendimento foi gravado.

O que foi assumido fica no arquivo e não aparece como ponto em aberto, porque isso faz parecer que o trabalho parou. Cite na resposta só a suposição que, se estiver errada, muda o tamanho da entrega. Não resuma a história nem descreva as seções do arquivo.

**Exemplo de conteúdo:**

> A história barra pedido acima do limite de crédito. O trabalho é pequeno, porque a consulta do limite vem da história vizinha. A importação noturna usa a mesma confirmação e passaria a ser barrada; assumi que ela fica de fora, porque esses pedidos já chegam aprovados. Nada impede de seguir para a especificação. O entendimento está em `.spec/PED-123/understanding.md`.

Quando um ponto for respondido, atualize o arquivo, em vez de criar outro.
