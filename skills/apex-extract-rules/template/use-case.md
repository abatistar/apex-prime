# UC-NNN — <Verbo objeto>

> **Planejado em <id da história>:** <o sistema ainda não faz isto | o sistema só faz os passos marcados com `[já existe]`>. <Só em caso planejado>

**Objetivo:** <o que o ator consegue ao final>
**Ator principal:** <pessoa e perfil, tarefa agendada ou outro sistema>

## Condições

- **Antes:** <o que outro caso ou sistema já garantiu, e este não verifica. Só se o fluxo não deixar claro>
- **Mesmo se falhar:** <o que fica garantido em qualquer falha. Só se as extensões não disserem>

## Cenário principal

1. <Ator> <realiza a ação que inicia o caso, no presente e na voz ativa. Se não for uma pessoa, diga o horário ou o evento>.
2. <Sistema> <realiza uma ação que deu certo>, conforme RN-1.
3. <Sistema> <conclui o objetivo>.

## Extensões

- **2a.** <Condição alternativa ou de falha detectável no passo 2, citando RN-N quando houver regra>:
  - 2a1. <Tratamento observável>.
  - 2a2. <Volta ao passo X | O caso termina em falha | O caso termina com sucesso>.
- **\*a.** <Condição que pode ocorrer a qualquer momento>:
  - \*a1. <Tratamento observável>.
  - \*a2. <Volta ao passo X | O caso termina em falha | O caso termina com sucesso>.

## Regras de negócio

- **RN-1:** Quando <evento>, o sistema <uma resposta verificável, com o valor exato>.
- **RN-2:** Se <condição indesejada>, então o sistema <uma resposta verificável>.

## Integrações

- **Entrada:** <rota, fila ou arquivo que inicia o caso, com os códigos de resposta> (`<repositório>`)
- <Lê de | Envia para> <sistema>: <contrato, como API, fila, arquivo ou tabela> (`<repositório>`)

## Casos relacionados

- <UC-XXX>: <relação, como "chega ao mesmo resultado sem validar o limite">

## Pontos de atenção

- **Estranho:** <o que o código faz e parece engano, e o efeito> — `<Classe.método>`
- **Não confirmado:** <o que o código não mostra e como confirmar>

## Origem

Lido em <AAAA-MM-DD>: <`repositório@hash curto`, um por repositório lido, ou "sem git">. <Só se faltou algo: Falta ler: <o quê, inclusive procedure ou sistema fora do repositório>.>

| Item | Onde |
| --- | --- |
| <RN-1> | <`Classe.método`. No que é plano, o critério da história, como CA07> |
| <Passo 3> | <`Classe.método`> |

## Histórico

- <AAAA-MM-DD>, <id da demanda ou "mapeamento inicial">: <passos, extensões ou regras incluídos, alterados ou removidos>
