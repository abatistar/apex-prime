# [<story-id>] [ITS] — <Título da story>

## Descrição

<3 a 5 frases em linguagem de negócio, sem nomes de código: o que muda, para quem e o efeito que se vê. Em uma história técnica, diga que nada muda para quem usa o sistema e o que a mudança interna garante.>

## O que muda

### <Nome do comportamento, como "Confirmação de pedido">

<Uma frase: o que o sistema passa a fazer de diferente aqui.>

- **D1:** <condição, resposta do sistema e resultado que se vê. Ex.: Quando o total do pedido passa do limite de crédito do cliente, o sistema recusa a confirmação com a mensagem "Limite de crédito excedido" e não grava o pedido.>
- **D2:** <...>

### O que não muda

<Um parágrafo: o que está perto da mudança e deve ficar como está. Omita se não houver.>

## Plano de implementação

Se o código estiver diferente do que este plano descreve, pare e avise o arquiteto.

### Decisões técnicas

<Só as que valem para mais de uma unidade. Omita se não houver.>

- **DT-1:** <decisão>, porque <motivo>. Descartado: <alternativa e por que não>.

### Unidades

#### U1 — <resultado, no imperativo>

**Sistema:** <nome (`repositório`)> · **Atende:** <D1, D2 | prepara D1> · **Depende de:** <unidades, ou "nenhuma">

<O que existe hoje, o que passa a acontecer e por que foi feito assim. Uma frase basta se a unidade altera um arquivo só.>

**Arquivos**

- `<caminho completo>` (<criar | alterar>): <método ou ponto exato, o que passa a fazer, o que precisa valer e o cuidado, com o motivo>

**Testes**

- `<Classe#metodo>`: prova D1
- Roteiro manual: <dado necessário, ação e resultado que se vê>: prova D2

**Verificação:** <comando ou ação, e o resultado esperado>

### Fora de escopo

<O que quem executa pode ficar tentado a fazer e não deve. Se encontrar um problema vizinho, avise o arquiteto e siga sem corrigir.>
