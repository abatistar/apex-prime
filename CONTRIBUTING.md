# Como contribuir com o Apex

O Apex melhora quando alguém o usa em uma história real e conta onde ele errou. Este guia explica como relatar um problema, alterar uma skill ou um agent e conferir o resultado.

O projeto é de uso interno. Leia a [licença](LICENSE.md) antes de contribuir ou compartilhar.

## Antes de tudo: nada de cliente no repositório

Vale para arquivos, exemplos, commits, issues e pull requests:

- **Não inclua** história, código, nome de sistema, print ou regra de negócio de cliente.
- **Não inclua** senha, token nem dado pessoal.
- **Use exemplos fictícios.** O padrão do projeto é uma loja, com pedido, estoque e limite de crédito.

Se algo assim for enviado por engano, avise o responsável pelo repositório na hora. Apagar o arquivo em um novo commit não basta, porque o conteúdo continua no histórico.

## Relatar um problema

Abra uma [issue](https://github.com/abatistar_indra/apex-prime/issues) com:

1. **O que você pediu**, com os dados do cliente trocados por fictícios.
2. **O que esperava e o que recebeu.** Mostre o trecho, e não só "ficou ruim".
3. **Onde aconteceu:** a skill ou o agent, a versão do Apex, o modelo usado e se foi na CLI ou no VS Code.
4. **Se acontece de novo** em uma sessão nova.

Os relatos mais úteis são os que mostram o Apex errando com confiança: uma regra que o código não confirma, um efeito colateral que passou ou um ITS em que foi preciso adivinhar.

## Propor uma mudança

1. Crie uma branch a partir da `main`, com um assunto só.
2. Faça a menor alteração que resolve o problema.
3. [Teste](#testar) e compare com a versão anterior.
4. Registre a mudança em "Não publicado", no [CHANGELOG.md](CHANGELOG.md), se ela for percebida por quem usa.
5. Faça os commits no formato [Conventional Commits](#mensagens-de-commit).
6. Abra um pull request que diga qual era o erro, o que mudou e como você testou.

Para uma skill nova, uma etapa nova no fluxo ou uma mudança no formato do ITS, abra uma issue antes. É melhor discordar da ideia do que do trabalho pronto.

## Mensagens de commit

Os commits e o título do pull request seguem o [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/):

```text
<tipo>(<escopo>): <descrição>
```

| Tipo | Quando | Versão |
| --- | --- | --- |
| `feat` | Acrescenta algo para quem usa, como uma skill ou uma seção no ITS | Menor |
| `fix` | Corrige ou melhora o comportamento de uma skill ou de um agent | Correção |
| `docs` | Muda só a documentação do projeto, como o `README.md` | Nenhuma |
| `refactor` | Reorganiza um arquivo sem mudar o comportamento | Nenhuma |
| `chore` | Cuida da manutenção, como o manifesto e o marketplace | Nenhuma |

- **Skill e agent não são `docs`.** São arquivos Markdown, mas mudam o que o Apex faz. Use `feat` ou `fix`.
- **O escopo é opcional.** Use o nome da skill ou do agent sem `apex-`, como `write-its` ou `jarvis`.
- **A descrição é curta**, em português, começa com minúscula e com verbo no presente, e não leva ponto final.
- **O motivo vai no corpo**, depois de uma linha em branco, quando a descrição não basta.
- **Mudança que quebra algo** leva `!` antes dos dois-pontos e um rodapé `BREAKING CHANGE:` que diz o que quem usa precisa fazer.

Exemplos:

```text
feat(write-its): adiciona seção de riscos ao ITS
fix(jarvis): junta as perguntas em uma só mensagem
docs: atualiza os passos de instalação
```

```text
feat(extract-rules)!: muda a pasta dos casos de uso

BREAKING CHANGE: mova os arquivos de docs/use-cases/ para a nova pasta.
```

## Onde cada coisa mora

| Você quer mudar | Altere |
| --- | --- |
| O procedimento de uma etapa | `skills/<nome>/SKILL.md` |
| Um detalhe usado só em parte da etapa | `skills/<nome>/references/` |
| O formato de um arquivo gerado | `skills/<nome>/template/` ou o modelo dentro do `SKILL.md` |
| O papel, a voz ou as ferramentas de um agent | `agents/<nome>.agent.md` |

O desenho depende de algumas separações. Preserve-as:

- **A extração não conhece a história.** `apex-extract-rules` recebe perguntas e repositórios. Quem liga a resposta à história é `apex-match-rules`.
- **Cada etapa lê o arquivo da anterior**, e não a história de novo.
- **O ITS basta sozinho.** Ele não cita o Apex, a `.spec/` nem os códigos da análise.
- **Os subagents só leem** e não veem a conversa. A delegação precisa levar tudo de que eles precisam.
- **Um fluxo novo é uma skill nova.** O Jarvis ganha só uma linha na tabela de pedidos.

## Regras de formato

O Apex segue o formato do GitHub Copilot.

**Skills**

- O `name` é igual ao nome da pasta, em minúsculas e com hífens, até 64 caracteres, e começa com `apex-`.
- A `description` tem até 1.024 caracteres, diz o que a skill faz e inclui "Use quando". É por ela que o modelo decide acionar a skill.
- O `SKILL.md` tem até 500 linhas. O que só serve a um caso vai para um arquivo de apoio.
- Os links são relativos ao próprio arquivo.

**Agents**

- Use os nomes oficiais em `tools`: `read`, `search`, `edit`, `execute`, `agent`, `web` e `todo`. O Jarvis também declara `skill`. Um nome desconhecido é ignorado sem erro.
- Subagent de leitura leva `user-invocable: false`, `strict-tools-list: true` e só ferramentas de leitura.
- O corpo tem até 30.000 caracteres.

## Como escrever uma instrução

- **Escreva só o que o modelo erraria sem ela.** Cada linha custa contexto em toda execução.
- **Explique o motivo.** Quem entende o motivo acerta o caso que a regra não previu.
- **Dê um caminho**, e não um menu de opções.
- **Seja rígido só onde a sequência é frágil**, como a ordem de gravação dos arquivos.
- **Corrija a causa.** Antes de acrescentar uma regra, veja se outra já trata do assunto ou se provocou o erro.
- **Use frases curtas e palavras comuns**, em português.

## Testar

**1. A skill é encontrada?** Na raiz do repositório:

```powershell
copilot --plugin-dir . skill list
```

As sete skills `apex-` devem aparecer. A que falta costuma ter erro no cabeçalho ou `name` diferente da pasta.

**2. Ela é usada?** Abra uma sessão na sua pasta de trabalho, com a sua cópia do Apex:

```powershell
copilot --plugin-dir C:\caminho\para\apex-prime
```

Faça um pedido que deve acionar a skill e um parecido que não deve. Se o Apex também estiver instalado como plugin, confira qual das cópias foi carregada.

**3. Ela melhorou?** Rode a mesma história com a versão anterior e com a nova, mais de uma vez e em sessões novas. O resultado de um modelo varia, e uma rodada boa não prova nada.

## Antes de abrir o pull request

- [ ] Não há dado de cliente, senha, token nem dado pessoal.
- [ ] A mudança trata de um assunto só.
- [ ] Os commits e o título do pull request seguem o Conventional Commits.
- [ ] As skills aparecem em `skill list`, e os links abrem.
- [ ] Comparei com a versão anterior em sessões novas.
- [ ] Atualizei o `README.md`, se mudou algo que ele descreve.
- [ ] Atualizei o `CHANGELOG.md`, se quem usa vai perceber a mudança.

## Versões

A versão fica no `plugin.json` e segue o [Versionamento Semântico](https://semver.org/lang/pt-BR/). No Apex, isso significa:

| Tipo | Quando | Exemplo |
| --- | --- | --- |
| Maior | Quebra algo que já é usado | Renomear uma skill ou mudar o local dos arquivos gerados |
| Menor | Acrescenta sem quebrar | Uma skill nova ou uma seção nova no ITS |
| Correção | Melhora o que já existe | Uma instrução mais clara ou um link corrigido |

Enquanto a versão começar com `0.`, uma versão menor também pode quebrar algo. Quando isso acontecer, o changelog avisa.

Para publicar, o responsável pelo repositório:

1. Atualiza a `version` no `plugin.json`.
2. Passa os itens de "Não publicado" para a nova versão no changelog, com a data.
3. Cria a tag `v<versão>` depois do merge.
