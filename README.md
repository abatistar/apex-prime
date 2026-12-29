<img alt="Apex Prime" src="assets/banner.png" />

# Apex Prime

**Skills e agents para o workflow de desenvolvimento.**

O Apex é um projeto de skills e agents que apoiam o workflow de desenvolvimento.

No planejamento de mudanças, quem conduz é o Jarvis, um agent que trabalha com o arquiteto de solução. Ele lê a história, investiga o que os sistemas fazem hoje, mostra o que a mudança atinge, avisa dos riscos e compara caminhos. A decisão é do arquiteto, e o resultado é o plano que um dev ou uma IA segue para implementar sem precisar adivinhar.

[Início rápido](#início-rápido) · [Como funciona](#como-funciona) · [Skills e agents](#skills-e-agents) · [Limites](#limites) · [Desenvolvimento](#desenvolvimento)

## Início rápido

**Você precisa de:** VS Code com o GitHub Copilot, git e acesso de leitura a este repositório e aos repositórios dos sistemas.

**1. Instale o plugin**

<img alt="Instalação do Jarvis no VS Code: abrir as customizações, adicionar o marketplace e instalar o plugin" src="assets/instalar-plugin.gif" />

1. Com o chat do Copilot aberto, aperte `F1` e execute **Chat: Open Customizations**.
2. Em **Plugins**, clique em **Manage Marketplaces** e depois em **Add Marketplace**. Digite `abatistar_indra/apex-prime` e aperte `Enter`. Isso só é preciso na primeira vez.
3. Clique em **Browse All**, encontre o `jarvis` e clique em **Install**. Quando o botão mudar para **Uninstall**, o plugin está instalado.

Para atualizar depois, aperte `F1` e execute **Chat: Update Plugins**.

**2. Prepare a pasta de trabalho**

Use a pasta que reúne os repositórios dos sistemas, com qualquer nome. O Apex cria nela a `.spec/` e a `docs/`, e não grava dentro dos repositórios:

```text
trabalho/
├── .spec/               ← arquivos de cada história e o que vale para mais de uma
├── docs/use-cases/      ← o que os sistemas fazem hoje e o que está planejado
├── loja-pedidos/        ← só leitura
└── loja-web/            ← só leitura
```

**3. Abra a pasta de trabalho no VS Code**

Use **File > Open Folder**. Se um repositório estiver em outro lugar, adicione a pasta dele depois da pasta de trabalho, com **File > Add Folder to Workspace**.

**4. Escolha o agent Jarvis e traga a história**

No chat do Copilot, escolha o **Jarvis** na lista de agents. Depois, cole a história ou informe o arquivo:

```text
Planeje a história do arquivo PED-123.md
```

## Como funciona

<img alt="Fluxo do Apex: a história passa por entender, especificar, cruzar com o sistema e definir o que muda. Se houver pendência aberta, o arquiteto decide. Depois, o ITS é escrito e vira o plano executável." src="assets/como-funciona.png" />

| Etapa | Pergunta que responde | Arquivo gerado |
| --- | --- | --- |
| 1. Entender | O que a história pede de verdade, e de que tamanho? | `.spec/<id>/understanding.md` |
| 2. Especificar | Como o sistema deve se comportar depois da entrega? | `.spec/<id>/spec.md` |
| 3. Cruzar com o sistema | O que já existe hoje, segundo o código? | `docs/use-cases/` |
| 4. Definir o que muda | Qual é a diferença, e o que ela atinge sem querer? | `.spec/<id>/delta.md` |
| 5. Escrever o ITS | O que fazer, em que ordem e como conferir? | `.spec/<id>/implementation-plan.md` |

O fluxo usa o id que vem na história e segue sem pedir aprovação a cada etapa. Ele só para quando depende do arquiteto, como em uma história sem id, uma decisão que o código não responde, um repositório sem acesso ou uma branch desatualizada. As perguntas vêm juntas, cada uma com a resposta recomendada.

Uma história interrompida continua da etapa em que parou. Se algo mudou nesse intervalo, só o que foi afetado é refeito.

### O que há em um ITS

- **O que muda:** exigências numeradas (D1, D2...), cada uma com condição, resposta do sistema e resultado que se vê.
- **Decisões técnicas:** o que foi escolhido, o motivo e a alternativa descartada.
- **Unidades:** partes do trabalho em ordem de execução, com arquivos, testes e verificação.
- **Fora de escopo:** o que não deve ser feito junto.

Um exemplo de exigência:

> **D1:** Quando o total do pedido passa do limite de crédito do cliente, o sistema recusa a confirmação com a mensagem "Limite de crédito excedido" e não grava o pedido.

O formato completo está no [modelo do ITS](skills/apex-write-its/template/its.md).

## Skills e agents

Converse com o Jarvis, e ele aciona a skill certa. Se quiser só uma parte do trabalho, chame a skill pelo nome, como `/apex-extract-rules`.

### Skills

| Skill | Use quando quiser |
| --- | --- |
| [`apex-plan-story`](skills/apex-plan-story/SKILL.md) | Levar uma história até o ITS ou retomar uma que já começou |
| [`apex-understand-story`](skills/apex-understand-story/SKILL.md) | Só entender uma história: objetivo, tamanho real e dependências |
| [`apex-write-spec`](skills/apex-write-spec/SKILL.md) | Transformar a história em regras que se possam testar |
| [`apex-match-rules`](skills/apex-match-rules/SKILL.md) | Saber o que o sistema já faz do que a história pede |
| [`apex-define-delta`](skills/apex-define-delta/SKILL.md) | Ver o que muda e os efeitos colaterais |
| [`apex-write-its`](skills/apex-write-its/SKILL.md) | Escrever ou corrigir o plano de implementação |
| [`apex-extract-rules`](skills/apex-extract-rules/SKILL.md) | Descobrir como um sistema se comporta hoje, com ou sem história |

### Agents

| Agent | Papel |
| --- | --- |
| [Jarvis](agents/apex-jarvis.agent.md) | Conversa com o arquiteto, investiga e conduz os fluxos |
| [`apex-code-explorer`](agents/apex-code-explorer.agent.md) | Lê o código em um contexto separado e devolve só as regras encontradas |
| [`apex-its-reader`](agents/apex-its-reader.agent.md) | Lê o ITS como quem vai implementar e aponta onde teria que adivinhar |

Os dois últimos são subagents de leitura, acionados pelas skills. Eles não aparecem para escolha.

## Princípios

- **O código confirma.** Nome de método, comentário e documentação são pistas. O que não foi visto fica como "não confirmado".
- **Suposição não é fato.** Ela fica registrada e nunca é apresentada como certeza.
- **Pergunta só quando trava.** O que o código responde não vira pergunta para o arquiteto.
- **O plano sai fechado.** Pendência é resolvida antes do ITS, e não dentro dele.
- **A decisão é do arquiteto.** O Apex recomenda, mostra o custo de cada caminho e segue o que for decidido.

## Limites

- **Só planejamento.** O Apex não implementa a mudança, não faz commit e não cuida de esteira nem de implantação.
- **Repositórios dos sistemas são só para leitura.** O Apex roda `git fetch` para saber se o código está atualizado e só atualiza a branch com a sua autorização.
- **Essas regras são instruções, e não bloqueios técnicos.** Leia os pedidos de permissão do Copilot antes de aprovar.
- **Senhas, tokens e dados pessoais** não devem ir para os arquivos gerados. As skills orientam a citar só o nome da configuração.
- **Revise o ITS antes de entregar.** Ele é feito por IA e pode errar.

## Desenvolvimento

```text
apex-prime/
├── .github/plugin/  ← marketplace.json, que lista o plugin para instalação
├── agents/          ← Jarvis e os subagents de leitura
├── skills/          ← uma pasta por skill, com SKILL.md e arquivos de apoio
└── plugin.json      ← manifesto do plugin
```

Para testar uma alteração sem instalar o plugin, carregue a sua cópia local:

```powershell
copilot --plugin-dir C:\caminho\para\apex-prime
```

As regras de formato, os testes e o caminho até o pull request estão em [CONTRIBUTING.md](CONTRIBUTING.md). O que mudou em cada versão está em [CHANGELOG.md](CHANGELOG.md).

## Licença

Uso interno da Minsait e do Grupo Indra. Todos os direitos reservados. Leia os termos em [LICENSE.md](LICENSE.md) antes de usar ou compartilhar.
