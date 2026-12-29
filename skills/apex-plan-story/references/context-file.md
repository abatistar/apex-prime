# Gravar em `.spec/context.md`

Este arquivo guarda o que vale para mais de uma história, para que ninguém precise responder a mesma pergunta duas vezes. Se ele não existir, crie-o só com a seção que vai usar. Se já existir com outra estrutura, mantenha a dele.

```markdown
# Contexto entre histórias

## Sistemas

- **<sistema>:** <o que faz>. Repositório: `<nome ou pasta>`. (<AAAA-MM-DD>, <origem>)

## Ambientes

- **<sistema>:** branch de referência: `<branch>`. (<AAAA-MM-DD>, <origem>)

## Decisões

- <o que foi escolhido>, porque <motivo>. Descartado: <alternativa>. Falta verificar: <condição, se houver>. (<AAAA-MM-DD>, <origem>)

## Combinados entre histórias

- <história> entrega <o quê>, e <outra história> espera por isso. (<AAAA-MM-DD>, <origem>)
```

A origem é a história ou quem informou. A branch de referência é a que mostra o código atual do sistema, usada para conferir se o repositório está atualizado.

- **Uma linha por anotação.** Se algo mudou, corrija a linha, em vez de acrescentar outra.
- **Só o que foi informado, decidido ou corrigido.** O que falta em uma linha fica de fora ou como "a confirmar". Não complete com uma dedução.
- **Deixe de fora** o que é só de uma história, o que o código ou um caso de uso já responde e qualquer senha, token ou dado pessoal.
