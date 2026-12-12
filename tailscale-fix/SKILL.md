---
name: tailscale-fix
description: Use quando o usuário invocar /tailscale-fix ou relatar que o DSH (ou outro serviço local) deixou de ser acessível pelo Tailscale enquanto funcionava antes, com sintoma de limite de tempo da conexão. Corrige a ponte entre o Windows, o Podman/WSL e o container, e diagnostica qual camada quebrou.
---

# Consertar o acesso remoto ao DSH pelo Tailscale

O caso já resolvido: DSH em container Podman sobre WSL2, acessado pelo Windows
via IP do Tailscale. Ontem funcionava, hoje dá limite de tempo da conexão.
O Tailscale estava aberto nas duas máquinas e o IP e a porta estavam corretos.

## Regra de ouro

**O timeout não é do DSH.** A pilha interna costuma estar intacta. Antes de
mexer em qualquer coisa, prove qual camada quebrou. Na prática, quase sempre é
a ponte Windows para o container, não o DSH.

Sinal que separa as camadas: **`localhost` funciona e o IP do Tailscale não.**

| Como o usuário acessa | Caminho | Diagnóstico |
|---|---|---|
| `localhost:3080` abre | repasse automático do WSL | o problema é a ponte do Tailscale ou a regra do `portproxy` |
| `localhost:3080` não abre | container ou Podman | o problema é mais embaixo, e a ponte nem entra na conta |

Peça esse teste primeiro. É o que mais economiza tempo.

## A arquitetura, já confirmada

```
Outra máquina (Tailscale)
  -> Windows (IP do Tailscale, 100.x.x.x)
    -> tailscale serve OU netsh portproxy
      -> máquina virtual do Podman/WSL
        -> container <IP-DO-CONTAINER>:3080 (proxy, Basic Auth)
          -> 127.0.0.1:3079 (DSH de verdade)
```

Pontos que importam:

- O **DSH escuta apenas em 127.0.0.1:3079**. Ele recusa `0.0.0.0` por decisão
  de segurança. A porta que se publica é a 3080, do proxy.
- O **proxy** (`/app/proxy/index.js`) escuta em `0.0.0.0:3080`, exige Basic Auth
  (`PROXY_USERNAME` e `PROXY_PASSWORD` no ambiente do PID 1) e faz a ponte.
- A **porta 3080 é a externa**. Não confunda com a 3079, que é interna.
- O container é Podman, não Docker. Não há `docker` nem `podman` instalado
  dentro dele. O gerenciamento é no lado Windows.

## A causa mais comum: regra em laço

Esta regra foi a que causou o problema:

```
netsh interface portproxy show all

Escuta em ipv4:             Conectar-se a ipv4:
Endereço        Porta       Endereço        Porta
<IP-TAILSCALE>   3080        127.0.0.1       3080
```

Ela escuta na 3080 e manda para `127.0.0.1:3080`, ou seja, **para ela mesma**.
O pacote gira em círculo até estourar o prazo. Isso produz exatamente o
sintoma relatado: limite de tempo, e não erro imediato.

Regra de leitura: se a porta de escuta e a porta de destino forem iguais e o
destino for o próprio Windows, é laço. Se o destino for `127.0.0.1` com porta
diferente, pode estar certo. Se o destino for um IP interno (`10.x`, `172.x`),
tende a envelhecer e quebrar a cada reinício do WSL.

## A correção recomendada

Preferir `tailscale serve`, que aponta para o `localhost` e não depende de
endereço que muda. No PowerShell **como administrador**:

```powershell
netsh interface portproxy delete v4tov4 listenport=3080 listenaddress=<IP-TAILSCALE>
tailscale serve --bg --tcp 3080 tcp://127.0.0.1:3080
```

Depois disso, o mesmo IP do Tailscale passa a entregar no mesmo lugar que o
`localhost` já atende.

## Verificação do que ficou configurado

```powershell
tailscale serve status
```

Saída saudável, vista no caso real:

```
|-- tcp://<MAQUINA>.<TAILNET>.ts.net:3080 (tailnet only)
|-- tcp://<IP-TAILSCALE>:3080
|-- tcp://[<IPV6-TAILSCALE>]:3080
|--> tcp://127.0.0.1:3080
```

As três primeiras linhas são **o mesmo endereço** em três formas: nome na
tailnet, IPv4 e IPv6. O `-->` indica o destino. Tudo converge para o
`localhost:3080`, que é o que se quer.

Confirmar também que a lista do `portproxy` ficou vazia, para não sobrar
configuração antiga brigando com a nova:

```powershell
netsh interface portproxy show all
```

Vazia é o esperado.

## O aviso que precisa ser lido

`(tailnet only)` significa que o acesso existe **apenas dentro da rede privada
do Tailscale**. É o desejado. Se aparecer `Funnel` ou um endereço `0.0.0.0`,
isso seria exposição para a internet, e é preciso avisar o usuário e corrigir.

## Alternativa: manter o portproxy

Só usar se o usuário preferir esse mecanismo. O destino precisa ser o endereço
da máquina do WSL, não `127.0.0.1`. Descobrir com `ipconfig`, procurando a
seção `vEthernet (WSL)` ou algo com `Podman`:

```powershell
netsh interface portproxy delete v4tov4 listenport=3080 listenaddress=<IP-TAILSCALE>
netsh interface portproxy add v4tov4 listenport=3080 listenaddress=<IP-TAILSCALE> connectport=3080 connectaddress=<IP do WSL>
```

Avisar que esse IP muda quando o WSL reinicia, e que por isso essa opção volta
a quebrar. É a razão para preferir o `tailscale serve`.

## Como testar a pilha interna, de dentro do container

Serve para provar que o DSH e o proxy estão bem, antes de culpar a ponte.

Listar as portas sem depender de `ss` ou `netstat`, que podem faltar:

```bash
awk 'NR>1{split($2,a,":");hex=a[2];d=0;
  for(i=1;i<=length(hex);i++){v=index("0123456789ABCDEF",toupper(substr(hex,i,1)))-1;d=d*16+v}
  if($4=="0A") print d}' /proc/net/tcp
```

Esperado: `3080` em `0.0.0.0` e `3079` em `127.0.0.1`.

Testar login e sessão pelo proxy:

```bash
TOKEN=$(grep -oE "token=[A-Za-z0-9._~-]+" /app/.dsh-web.log | tail -1 | cut -d= -f2)
```

Um `GET /?token=...` deve devolver **303** com cookie `dsh-auth-...`. Um
`GET /` com esse cookie deve devolver **200** com HTML. O upgrade de WebSocket
em `/api/remote.mux` deve devolver **101**.

Se esses três passarem, o DSH está saudável e o defeito é na ponte. Diga isso
com clareza, para o usuário não perder tempo procurando defeito no DSH.

## Armadilhas já encontradas

- **Não confiar no `/etc/hosts` do container.** Ele pode trazer
  `host.containers.internal` apontando para um IP antigo (no caso real,
  `<IP-ANTIGO>`, enquanto o gateway real era `<IP-DO-GATEWAY>`). Endereço velho ali
  é indício de máquina virtual recriada.
- **Não confundir Git Bash com WSL.** O prompt com `system32` e o erro
  `hostname: command not found` indicam Git Bash. No WSL o prompt mostra `~$`.
- **`hostname -I` pode não existir** em instalação mínima. Alternativas:
  `ip -4 addr show eth0`, ou olhar pelo Windows com `ipconfig`.
- **Timeout e não recusa** significa pacote que sai e ninguém responde. Se
  fosse porta fechada, viria `ECONNREFUSED`. Guardar essa distinção.
- **O container reiniciar não invalida o login.** A chave de assinatura do
  cookie fica em `$DSH_HOME/.credentials.yaml`, que está em volume persistente.
  O arquivo `/app/.dsh-launch-token` pode ficar defasado após reinício, mas o
  proxy relê `/app/.dsh-web.log`, então o login continua funcionando.

## O teste que separa "rede" de "navegador"

Antes de investigar a ponte, perguntar: **outro dispositivo ou outro navegador
abre?** Se o celular abre e o computador não, o defeito não é de rede nem de
ponte. É do navegador que está reclamando.

No caso real, o Firefox dizia "a página não está redirecionando corretamente"
enquanto o Chrome do celular entrava normalmente, pelo mesmo IP e pela mesma
porta. O problema estava nas configurações de privacidade do Firefox.

Lição: "não está redirecionando corretamente" e "muitos redirecionamentos" são
mensagens de **navegador**, não da aplicação. Investigue no navegador antes de
mexer em regra de porta.

## Cenário: o laço de redirecionamento (401 e 303 alternando)

> **Atualizado em 11/12/2026.** Este laço foi eliminado no proxy. Hoje a raiz
> nunca responde 3xx e o navegador não precisa guardar cookie nenhum. O texto
> abaixo descreve o mecanismo antigo, que continua útil para reconhecer o
> sintoma caso a correção se perca. A seção "A correção de 11/12/2026" diz o
> que checar primeiro.

Sintoma: aparece o popup de usuário e senha, credencial é aceita, e então o
navegador exibe "a página não está redirecionando corretamente".

Como se formava o laço:

1. Navegador pede `/` sem credencial.
2. Proxy responde **401** com `WWW-Authenticate: Basic`. Abre o popup.
3. Usuário digita a senha, o navegador reenvia `/` com `Authorization`.
4. Proxy aceita, repassa ao DSH, que responde **303** para `./` e manda o
   cookie `dsh-auth-...` (`SameSite=Strict`, `Path=/`, `HttpOnly`).
5. Browser segue o 303 para `/`, mas **não guarda ou não envia** o cookie.
6. Volta ao passo 1. A cada volta o popup reaparece, e o navegador desiste com
   a mensagem de redirecionamento.

O passo 5 é o que quebrava, e ele dependia do navegador, não da ponte.

Causas comuns no Firefox: cookies bloqueados, modo de privacidade estrita,
proteção contra rastreamento bloqueando o cookie de primeira parte, extensão de
privacidade, ou cookies de sites limpos a cada fechamento.

## Mecanismo antigo, reproduzido e provado (pré 11/12/2026)

O proxy tinha auto-login: quando o DSH devolvia 401 na raiz, o proxy relia o
launch token do log e repetia a requisição, recebendo **303 para `./` com um
cookie novo**. Consequência importante:

**A raiz nunca respondia 200 sem o cookie, e nunca respondia 401 depois que o
Basic Auth passou.** Ou o cookie era aceito (200), ou o proxy emitia 303 e
tentava de novo. Se o navegador não guardasse ou não enviasse esse cookie, o
ciclo 303 para `./` se repetia para sempre, e aparecia
`ERR_TOO_MANY_REDIRECTS`.

Medido no caso real, antes da correção:

- Com o cookie guardado: salto 1 devolvia 303, salto 2 devolvia 200.
- Sem guardar o cookie: dez saltos seguidos de 303. Laço confirmado.

Isso significa que a mensagem "redirecionamento em excesso" **não era** um
defeito da rede, do Tailscale ou das portas. Era o navegador recusando o cookie
`dsh-auth-*`. E qualquer navegador podia entrar nesse estado, o que explicava o
vaivém de "funciona no Chrome, não no Firefox" e depois o contrário.

## A correção de 11/12/2026

O proxy em `/app/proxy` passou a ser o dono da sessão:

- troca o launch token por um cookie `dsh-auth-*` uma vez, guarda em memória e
  injeta em toda requisição encaminhada, inclusive `/api/...` e o WebSocket
  `/api/remote.mux`;
- a raiz (`/` e `/index.html`) nunca responde 3xx: segue redirecionamentos
  internamente e, se não vier 200, entrega uma página de diagnóstico com status
  200 ("DSH: a página não abriu");
- apaga os cookies `dsh-auth-*` velhos do navegador e não deixa o upstream
  gravá-los no navegador;
- renova sessão e token sozinho quando o DSH responde 401 ou quando o token
  muda.

Código, testes e rollback ficam em `/root/Ambiente/proxy-dsh`, publicado em
`github.com/markus-aiassistant-gustassou/dsh-proxy`. O `LEIAME.md` de lá tem o
detalhe técnico.

### Se o laço voltar, nesta ordem

1. Ver o endereço `/__dsh-status` no navegador (ou com a senha do Basic Auth).
   Ele mostra se o DSH responde, se a sessão está presente e quando expira.
2. Rodar a suíte de dentro do container, com o usuário e a senha do Basic Auth:
   `node /root/Ambiente/proxy-dsh/testes.mjs http://127.0.0.1:3080 <usuario> <senha>`
   Se `GET /` devolver 303, o proxy em execução é o antigo.
3. Causa mais provável do proxy antigo estar no ar: o container foi **recriado**
   (imagem nova, `podman rm` + `run`), e `/app` não é volume, então voltou ao
   original. Rode `bash /root/Ambiente/proxy-dsh/aplicar.sh` e reinicie o
   container. Um simples `restart` preserva a correção.
4. Se aparecer a página "DSH: a página não abriu", o problema é do DSH, não do
   navegador: confira se o `dsh web` está de pé em `127.0.0.1:3079` e se o token
   aparece em `/app/.dsh-web.log`.

## Como isolar rapidamente

1. Testar a cadeia interna com guarda de cookie. Se der 303 seguido de 200, o
   servidor está certo e o problema é do navegador.
2. Testar o mesmo endereço em janela privada. Se funcionar na privada, é estado
   do perfil (extensão, bloqueio de cookie, política de privacidade).
3. Testar pelo nome da máquina na tailnet em vez do IP. Se o nome funcionar,
   o problema é específico do cookie no endereço IP.

## Como confirmar que é o navegador

Antes de culpar o navegador, confirme que o proxy corrigido está no ar: a suíte
de `/root/Ambiente/proxy-dsh/testes.mjs` e o endpoint `/__dsh-status` mostram
isso. Se `GET /` devolver 303, o navegador está falando com o proxy antigo e o
problema não é dele.

Com o proxy corrigido, a página carrega mesmo sem cookie, então um navegador que
"não funciona" só pode falhar de duas formas: Basic Auth (popup ou 401) ou a
página de diagnóstico do DSH. Nenhuma das duas é laço de redirecionamento.

Se a correção se perder (container recriado), o teste antigo volta a valer: peça
um teste em janela privada do navegador que falha. Se funcionar na privada, é
extensão ou configuração de cookie; se falhar também, tente outro navegador.

## O que NÃO é a causa neste caso

Tudo isto foi verificado e estava correto, com a falha acontecendo:

- A pilha interna respondeu 200 nos quatro cenários testados, incluindo Host
  externo, Host do nome na tailnet, cookie inválido e requisição nova.
- O `tailscale serve status` mostrava tudo convergindo para `127.0.0.1:3080`.
- A regra do `portproxy` estava vazia, sem conflito.
- O container estava no ar havia 18 horas, com as portas certas.

Se os testes internos passam e um navegador falha enquanto outro funciona, não
gaste tempo mexendo em porta, proxy ou Tailscale. A exceção é o proxy de
`/app/proxy`: desde 11/12/2026 ele não depende mais do cookie do navegador, e se
a correção tiver se perdido o sintoma volta. Nesse caso, olhe primeiro o passo
3 de "Se o laço voltar".

## Como conduzir o usuário

A pessoa não é versada em código. Por isso:

- Um comando por vez, no PowerShell, dizendo antes em qual janela rodar.
- Dizer o que a saída significa, e pedir só o trecho que importa.
- Nunca pedir para ele interpretar saída crua sem explicação.
- Não presumir conhecimento de terminal, rede ou WSL.
- Começar pelo teste do `localhost`, que é o mais informativo e o mais simples.

## Resumo do caso real, para reconhecer o padrão

Sintoma: acesso pelo IP do Tailscale dava limite de tempo, enquanto o DSH
funcionava. Causa: regra do `portproxy` mandando a 3080 para `127.0.0.1:3080`,
em laço. Correção: remover a regra e usar `tailscale serve` apontando para o
`localhost`. Resultado: passou a funcionar, e a configuração ficou resistente a
reinícios do WSL.
