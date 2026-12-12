---
name: dsh-ponte
description: Use quando o usuário invocar /dsh-ponte ou pedir para enviar arquivos para a pasta do Windows, receber arquivos dela, ou conferir se a ponte entre o DSH e o Windows está funcionando.
---

# Ponte de arquivos entre o DSH e o Windows

Duas pastas espelhadas. O que entra em uma aparece na outra em até 5 segundos,
desde que o container `dsh-ponte` esteja rodando no Windows.

| Lado | Caminho |
|---|---|
| DSH (aqui) | `/root/Ambiente/entregas` |
| Windows (do usuário) | `C:\Users\<SEU_USUARIO>\DSH` |

Regras da ponte: arquivo que só existe de um lado é copiado. Arquivo com o mesmo
nome e conteúdo diferente dos dois lados nunca é sobrescrito, só gera aviso no
log. Apagar de um lado apaga do outro, e a cópia vai para `_apagados`.

## Enviar arquivos para o Windows

O pedido típico é `/dsh-ponte planilha 1, 2 e 3`, que significa enviar esses
arquivos. O texto depois do `/dsh-ponte` é o pedido em si, em linguagem comum.

1. **Localize cada arquivo de verdade.** Use `find`, `ls` ou `glob` no workspace
   e nas pastas citadas. Nunca copie um arquivo inventado nem um "parecido"
   sem avisar.
2. **Se algum não for encontrado**, diga qual faltou e onde você procurou.
   Envie os que achou e deixe claro o que ficou pendente.
3. **Copie para `/root/Ambiente/entregas`** mantendo o nome original:
   `cp -p "<origem>" /root/Ambiente/entregas/`
4. **Se já existir arquivo com o mesmo nome** em `entregas`, não sobrescreva.
   Renomeie com data e hora: `nome-AAAAMMDD-HHMM.ext`, e avise o nome final.
5. **Confira com `ls -la`** que o arquivo está em `entregas`, com tamanho
   plausível, e cole a saída na resposta.
6. **Ajuste a permissão** para `chmod 666` no arquivo copiado. Sem isso ele pode
   sair como `-rw-------` e o Windows reclamar de acesso negado ao abrir.
7. **Responda** com a lista dos nomes finais e a frase: "aparece em
   `C:\Users\<SEU_USUARIO>\DSH` em até 5 segundos". Só diga isso se o passo 5 passou.

## Receber arquivos do Windows

A ponte já copia sozinha para `entregas`. Basta procurar ali. Se o usuário
disser que colocou um arquivo no Windows e ele não estiver em `entregas`, não
invente: confira a listagem, espere alguns segundos e reconfira.

## Interpretar pedidos

- `/dsh-ponte planilha 1, 2 e 3` = três arquivos diferentes. Trate cada um.
- `/dsh-ponte o relatório de ontem` = um arquivo, provavelmente recente.
  Procure por data de modificação antes de perguntar.
- Se o pedido for vago demais para achar o arquivo, faça uma pergunta curta com
  as opções que você encontrou, em vez de adivinhar.

## Quando o arquivo não aparece no Windows

Primeiro confirme que ele está em `entregas`. Depois passe ao usuário, um
comando por vez, no PowerShell:

```powershell
podman ps
podman logs --tail 20 dsh-ponte
podman start dsh-ponte
```

`podman ps` mostra se o container está de pé. O log mostra linhas `saida` (foi
para o Windows) e `entrada` (veio do Windows). Se o container não estiver na
lista, o terceiro comando religa.

## O que nunca fazer

- Apagar arquivos de `entregas` sem pedido explícito do usuário.
- Sobrescrever arquivo que já existe dos dois lados.
- Mover ou apagar a pasta `entregas` inteira.
- Dizer que o arquivo chegou ao Windows como fato. Você só observa o lado do
  DSH; a confirmação é do usuário, olhando o Explorador.
