# Skills do DSH

Skills para o [DeepSeek Harness](https://github.com/deepseek-ai) que resolvem
problemas concretos do dia a dia: escrever sem cara de robô, adaptar a resposta a
quem tem TDAH, ensinar um assunto novo, mover arquivos entre o container e o
Windows, e consertar o acesso remoto quando ele para de funcionar.

## O que é uma skill

Uma skill é uma pasta com um arquivo `SKILL.md`. O DSH lê o campo `description` do
cabeçalho e carrega as instruções quando o pedido do usuário combina com ele. Não
precisa de instalação nem de código: é texto que ensina o agente a fazer uma
tarefa do jeito certo.

Para instalar, copie a pasta para `~/.dsh/skills/`:

```bash
cp -r humanizar ~/.dsh/skills/
```

A skill passa a valer na próxima conversa.

## As skills

| Skill | Para quê |
|---|---|
| `humanizar` | Reescrever texto em português com cara de IA para soar humano, sem mudar o que ele diz |
| `humanizer` | A mesma ideia em inglês |
| `tdah` | Moldar a resposta para uma pessoa com TDAH: próxima ação primeiro, tarefas numeradas, estado reafirmado |
| `teach` | Ensinar um conceito novo, com verificação de entendimento em vez de despejo de conteúdo |
| `dsh-ponte` | Mover arquivos entre o container do DSH e uma pasta do Windows, com espelhamento em dois sentidos |
| `tailscale-fix` | Diagnosticar por que o DSH deixou de responder pelo Tailscale, quando funcionava antes |

## As duas skills de infraestrutura

`dsh-ponte` e `tailscale-fix` descrevem um ambiente específico: DSH em container
Podman sobre WSL2, acessado pelo Windows, com um proxy na frente. Elas foram
escritas a partir de um caso real que quebrou e foi consertado.

Se o seu ambiente for parecido, servem quase como estão. Se for diferente, o valor
está no método: a `tailscale-fix` ensina a provar qual camada quebrou antes de
mexer em qualquer coisa, e a `dsh-ponte` ensina a regra de não sobrescrever arquivo
divergente dos dois lados.

Os valores de rede foram trocados por marcadores (`<IP-TAILSCALE>`,
`<SEU_USUARIO>`) antes da publicação. Preencha com os seus ao usar.

## Licença

MIT. Use, copie, altere e republique.
