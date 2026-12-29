---
name: apex-plan-story
description: Leva uma história até o ITS, passando por entendimento, especificação, regras do sistema e delta, sem parar enquanto nada impedir. Use quando o arquiteto trouxer uma história ou demanda, pedir para planejá-la ou quiser continuar uma que já começou.
argument-hint: "[história ou id]"
---

# Planejar uma história

Este fluxo recebe uma história e entrega o ITS, o plano completo de uma mudança, sem nada em aberto. As decisões que só o arquiteto pode tomar são levadas a ele antes de o ITS ser escrito. Cada parada sem necessidade devolve a ele um trabalho que era seu.

## Etapas

| Etapa | Skill | Resultado |
| --- | --- | --- |
| 1. Entender | `apex-understand-story` | `.spec/<id>/understanding.md` |
| 2. Especificar | `apex-write-spec` | `.spec/<id>/spec.md` |
| 3. Cruzar com o sistema | `apex-match-rules` | `docs/use-cases/`, com os links em `spec.md` |
| 4. Definir o que muda | `apex-define-delta` | `.spec/<id>/delta.md` |
| 5. Escrever o ITS | `apex-write-its` | `.spec/<id>/implementation-plan.md` |

Acione cada skill só quando chegar na etapa. Se não conseguir pelo nome, abra `../<nome da skill>/SKILL.md`, a partir desta pasta.

As pastas `.spec/` e `docs/` ficam na pasta de trabalho: a primeira pasta aberta ou, no terminal, aquela em que a sessão começou. **Os repositórios dos sistemas são só para leitura.** Se a pasta de trabalho for o repositório de um sistema, peça outra antes de gravar.

## 1. Descubra de onde partir

**História nova:** se `.spec/<id>/` não existir, defina o id como a primeira etapa manda, antes de criar qualquer pasta. Com o id claro, siga sem parar.

**História já começada:** veja os arquivos dela e continue da primeira etapa que falta. A terceira está pronta quando todo comportamento de `spec.md` tem um caso de uso ligado ou está registrado como não confirmado. Se o delta estiver pronto com pendência sem resposta, comece por ela, como no passo 4.

Antes de continuar, veja pelas datas de modificação se algo ficou para trás:

| Se mudou | Refaça |
| --- | --- |
| A história | O entendimento e, na ordem, o que ele afetar |
| `understanding.md`, `spec.md` ou um caso de uso ligado, depois de `delta.md` | Só as mudanças afetadas do delta |
| `delta.md`, depois de `implementation-plan.md` | As unidades afetadas |

Se as datas não ajudarem, como em arquivos recém-copiados, compare o conteúdo. Conte ao arquiteto o que foi refeito e por quê. Fora isso, refaça uma etapa pronta só se ele pedir. Se ele pedir uma etapa específica, faça só ela.

A pasta `.spec/` fica fora do git, e a busca do editor pode ignorá-la. Abra os arquivos pelo caminho.

## 2. Confira os repositórios logo no começo

Se já der para saber quais repositórios a história toca, pelo texto que veio, por `.spec/context.md` ou pelas pastas abertas, siga [../apex-extract-rules/references/check-branch.md](../apex-extract-rules/references/check-branch.md) antes da primeira etapa. A branch esperada é a que está em "Ambientes", no `context.md`.

Em uma história nova, se faltar algum commit da branch esperada, pergunte antes de começar se atualiza, dizendo quantos faltam em cada repositório e em relação a qual branch. Se também precisar perguntar o id, junte tudo na mesma mensagem. Assim o fluxo não para no meio. Como ainda não se sabe o que a história toca, qualquer atraso entra na pergunta.

Se ainda não der para saber quais são, a terceira etapa faz a conferência.

## 3. Percorra as etapas

Siga a skill, grave o resultado e **passe para a próxima sem pedir confirmação**.

- **Entre as etapas**, escreva no máximo uma frase com o que descobriu. A seção "Resposta" de cada skill vale só quando ela é usada sozinha.
- **Use o que foi gravado** e não releia a história.
- **Se o código resolver uma suposição**, corrija `understanding.md` e `spec.md` antes de seguir. Só leve ao arquiteto o ponto que o código não respondeu.
- **Se houver uma escolha do arquiteto ou uma pergunta que não trava a etapa atual**, siga com a recomendada até o delta e registre-a em "Pendências". Ela é resolvida ali, junto com as outras, antes do ITS.
- **O que servir para outras histórias** vai para `.spec/context.md`, no formato de [references/context-file.md](references/context-file.md): sistema, ambiente, decisão ou combinado.
- **Delegue só** a `apex-code-explorer` e `apex-its-reader`, quando a skill da etapa pedir.

## 4. Quando parar

Pare antes do fim só nestes casos:

- A história não traz um id, ou traz mais de um para ela mesma.
- **O delta ficou pronto com pendência aberta.** Leve todas ao arquiteto em uma mensagem só, cada uma com a sua recomendação e o que muda conforme a resposta. Ele pode responder, aceitar ou tirar o item desta mudança. Grave a resposta no delta, como a `apex-write-its` explica, e siga para o ITS. Sem pendência aberta, não pare.
- Falta uma resposta que nenhuma suposição segura substitui, e ela trava todo o resto. Se trava só uma parte, siga com as outras até o delta e pergunte ali.
- A skill da etapa não está instalada. Avise qual falta, em vez de improvisar a etapa.
- O código do sistema não está acessível. Conclua as etapas anteriores e peça o caminho.
- A conferência do repositório pediu uma decisão do arquiteto.
- O próximo passo gravaria algo fora de `.spec/` e `docs/use-cases/`. Este fluxo não altera o código dos sistemas nem faz commit. O terminal serve só para consultar o git e para a atualização que o arquiteto autorizar.

## 5. Resposta

Responda curto e claro, para quem não vai reler os arquivos, nesta ordem. Os nomes em negrito dizem o que entra e não aparecem como títulos na resposta:

1. **Onde chegou:** o que a história pede de verdade e até que etapa o trabalho foi.
2. **O que mais muda a solução:** a descoberta, o efeito dela e a sua recomendação. Uma, ou duas se forem independentes. Se houver uma escolha do arquiteto, mostre a alternativa e o que se perde em cada caminho.
3. **O que falta do arquiteto:** se o fluxo parou, as perguntas que o travam, juntas, cada uma com a resposta que você recomenda. Se o ITS estiver escrito, a unidade que merece mais atenção na revisão. Se uma etapa ou revisão foi pulada, diga qual.
4. **Arquivo:** só o link do ITS ou, se ele ainda não existir, o do último arquivo gravado.

Não liste as suposições. Diga só quantas ficaram registradas no delta e cite a que mais mudaria a entrega se estiver errada.
