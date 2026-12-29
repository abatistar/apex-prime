# Gravar um caso de uso

Siga este arquivo só quando for para gravar, junto com o modelo `template/use-case.md` desta skill.

## Arquivo, número e índice

Grave cada caso em `docs/use-cases/UC-NNN-<titulo-curto>.md`, na pasta de trabalho, como `UC-001-confirmar-pedido.md`. O nome não leva o id de nenhuma demanda, porque outras vão usar o arquivo.

Use o número seguinte ao maior do catálogo. Se ele estiver em um repositório git, veja também as outras branches, com `git log --all --format= --name-only -- docs/use-cases`. Se dois casos chegarem com o mesmo número, muda o mais novo, junto com os links para ele.

Mantenha o índice `docs/use-cases/README.md`, com uma linha por caso, em ordem de número. Se ele ainda não existir, crie com os casos que já estão na pasta. Se já existir em outro formato, siga o dele.

```markdown
# Casos de uso

| Caso | Situação | Resumo |
| --- | --- | --- |
| [UC-001 — Confirmar pedido](UC-001-confirmar-pedido.md) | existe | O cliente confirma o pedido, e o sistema valida o limite de crédito e reserva o estoque. |
```

O resumo é uma frase curta, com o que o ator quer e o que o sistema faz de essencial. É por ele que se decide abrir o caso. Atualize a linha quando o nome, a situação ou o comportamento resumido mudarem. Se o índice e o caso divergirem, vale o caso.

## Situação

O caso só traz um aviso no topo quando é plano. Sem aviso, ele descreve o que o sistema faz hoje. No índice, a coluna "Situação" mostra os dois.

| Situação | Quando usar | Quem grava |
| --- | --- | --- |
| existe | O que está escrito foi lido no código, mesmo que a busca só tenha achado parte do que foi perguntado | `apex-extract-rules` |
| planejado (<id da história>) | É plano: o fluxo não existe, ou a história completa um que já existe | `apex-match-rules` |

Um caso antigo pode trazer a situação em uma linha própria. Nela, "novo" e "existe em parte" querem dizer "planejado".

## Conteúdo

- **Um caso é um objetivo completo do ator.** Um clique, uma validação ou um método é passo, extensão ou regra. A maioria dos pedidos toca de um a três casos. Um fluxo usado por mais de um ator vira um caso só, e os casos dos outros atores o citam.
- **O primeiro passo diz como o caso começa**, como "O cliente confirma o pedido" ou "Todo dia às 2h, a tarefa busca os pedidos pendentes".
- **Extensão ou outro caso?** Se faria sentido o ator iniciar aquilo sozinho, é outro caso. Se só acontece no meio deste fluxo, é extensão. Um cenário com dois caminhos principais, como "Para logs…" e "Para relatório…", vira dois casos. Um com mais de nove passos costuma esconder dois.
- **Toda extensão tem desfecho:** volta a um passo ou encerra o caso, com sucesso ou em falha. Uma falha que o fluxo detecta é extensão, e não condição de "Antes".
- **"Condições" só entra se disser algo novo.** "O PID foi informado" e "o serviço acessa o banco" não acrescentam nada: omita.
- **Uma regra dá uma resposta só.** Se o sistema faz duas coisas, são duas regras. A regra não cita passo nem extensão: o fluxo é que cita a regra. As formas "Quando <evento>, o sistema…" e "Se <condição>, então o sistema…" ajudam, mas não são obrigatórias.
- **Toda regra é citada por um passo ou uma extensão.** Se ela não couber no fluxo, é ponto de atenção. Uma exceção fica dentro da regra que ela muda, e não em outra regra que a contradiz.
- **Cada fato aparece uma vez.** O cenário conta só a sequência que dá certo e cita a regra pelo número: "O sistema valida o nome, conforme RN-1", e não "valida o nome e rejeita valor vazio". A condição e o valor exato ficam na regra. O desvio fica na extensão.
- **Todo passo do sistema e toda regra têm origem.** Ela fica na tabela "Origem", e não no meio do texto. Cada regra tem a própria linha, com o método que a prova. Passos seguidos do mesmo método podem dividir uma. No que existe, use `Classe.método`, sem o caminho. Se não houver classe, use o nome do arquivo. Com mais de um repositório, comece pelo nome dele, como `loja-pedidos: PedidoService.confirmar`. No que é plano, é só o identificador do critério da história, como CA07. Se o passo só aplica uma regra, basta a linha da regra. Quem altera um passo ou uma regra confere a linha dele na tabela.
- **Os números não mudam.** Outros documentos citam "UC-001/RN-2". Uma regra que deixou de existir vira "**RN-2:** removida (<demanda ou data>)", e o número não é reaproveitado.
- **"Origem" começa com o que foi lido.** Em "Lido em", guarde o último commit lido de cada repositório, porque é por ele que se sabe se o código mudou. Se o cenário, os desvios ou os outros caminhos até o mesmo ponto não foram todos lidos, diga em "Falta ler" o que ficou de fora. Vale também para procedure, configuração ou sistema que participa do fluxo e está fora do repositório. Em um caso planejado, omita as duas informações.
- **Omita a linha ou a seção sem conteúdo.** Seja breve sem perder clareza: cada regra aparece uma vez só, com o necessário para ser entendida. O histórico tem uma linha por revisão, e nenhuma é apagada.

O caso não leva o texto dos critérios de aceite nem diagrama. Rota, fila e código de resposta ficam em "Integrações". Detalhe interno que não muda o resultado, como o tipo de thread, não entra. Fora de "Origem", "Integrações" e "Pontos de atenção", use nome técnico só quando o valor exato importar, como o nome de uma configuração. O que o código não mostra vai para "Pontos de atenção", como "Não confirmado". Nunca grave senha, token ou dado pessoal.

Antes de terminar, confira:

- toda extensão tem desfecho
- toda regra citada existe, e toda regra em vigor é citada
- nenhuma regra contradiz outra
- todo passo do sistema e toda regra em vigor têm origem
