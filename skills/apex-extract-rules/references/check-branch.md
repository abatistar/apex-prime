# Conferir se o repositório está atualizado

Uma regra lida em código velho parece certa e está errada. Faça esta conferência uma vez por repositório em cada conversa, antes de ler o código.

## 1. Descubra a branch esperada

Use a que foi informada por quem pediu. Se ninguém informou, use a principal do repositório:

```text
git -C <repositório> symbolic-ref --short refs/remotes/origin/HEAD
```

Se o comando não responder, pergunte ao arquiteto uma vez qual é a branch.

## 2. Compare

```text
git -C <repositório> fetch --quiet
git -C <repositório> status -sb
git -C <repositório> rev-list --count HEAD..origin/<branch esperada>
git -C <repositório> diff --stat HEAD...origin/<branch esperada>
```

O `fetch` só busca informação e não mexe nos arquivos. O último comando mostra o que mudou na branch esperada e ainda não está aqui. Compare os caminhos dele com os nomes de telas, tarefas, tabelas e classes que interessam ao pedido.

## 3. Decida

| Situação | O que fazer |
| --- | --- |
| Atualizado | Siga sem comentar |
| Atrasado, sem mudança no que interessa | Avise em uma frase e siga |
| Atrasado no que interessa, ou não dá para saber | Pare, diga quantos commits faltam e o que eles tocam, e ofereça atualizar |
| Em outra branch, sem faltar nenhum commit da esperada | Siga nela e avise em uma frase, com o nome das duas e quantos commits ela tem a mais |
| Em outra branch, faltando commits da esperada | Pergunte se é essa mesmo, com o nome das duas e quantos commits faltam |
| Com alterações locais em arquivos do repositório | Avise e não atualize. O que está ali pode ser trabalho de alguém |
| Sem rede, sem acesso ou sem git | Diga que não deu para conferir e siga |

Junte os repositórios em uma pergunta só.

**Atualize só depois do sim do arquiteto**, na branch esperada, com `git -C <repositório> pull --ff-only`. Se o comando falhar, mostre o motivo e deixe a solução com ele. Não use `merge`, `rebase`, `reset` nem `stash`, e não troque de branch.

Se ele preferir não atualizar, siga com o que existe e diga na resposta que a leitura foi feita em código atrasado.
