# Capítulo 6 – Serviços de Suporte (DNS, DHCP, NAT)

Resumo para estudo, feito a partir dos slides `LCC-SCR-7.pdf` (41 páginas), da transcrição da aula de 11/12/2026 e dos teus apontamentos.

> 💡 **Numeração dos slides**
> Uso o **número impresso** em cada slide, como nos teus apontamentos (ex.: "slide 36"). No PDF, a página é esse número **mais 1** (o slide 36 é a página 37). A primeira página é o título e não tem número.

| Marca | Significado |
|---|---|
| 🔥 | Enfatizado pela professora |
| ✍️ | Só nos teus apontamentos |
| 📄 | Só no slide (a professora passou depressa) |
| ⚪ | Não sai no teste |
| 📑 | Ligação ao slide correspondente |
| ⚠️ | Armadilha / pergunta típica de Verdadeiro-Falso |

> 🎯 **Saem os 3 serviços no teste**
> Nos apontamentos: "DNS, DHCP, NAT (sai os 3 no teste)". A professora disse também que esta parte foi dada com mais leveza, com **dois ou três slides fundamentais** e vários só para dar o conceito (a transcrição desta frase é confusa, por isso toma-a como indicação geral). Por isso marquei bem os slides em que ela se demorou.


---

## 1. Porque temos estes 3 serviços?

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("DNS – a mãe das mães: traduz os nomes em IP")

| Serviço | Para que serve | Exemplo dado na aula |
|---|---|---|
| **DNS** (Domain Name System) | Traduz **nomes em IPs** (e IPs em nomes), e faz muito mais (registos de mail, serviços, etc.) | Dizes "google" e o DNS descobre o IP do servidor. Sem DNS, deixa de haver correspondência entre nomes e números |
| **DHCP** (Dynamic Host Configuration Protocol) | **Configura automaticamente** uma máquina na rede: IP, gateway por defeito e servidor de DNS | Abres o portátil e já tens IP, gateway e DNS, sem configurar nada à mão |
| **NAT** (Network Address Translation) | Permite que várias redes **reutilizem os mesmos IPs privados** e saiam para a Internet com IPs públicos únicos | Todas as casas usam 192.168.x.x e todas acedem à Internet |

> 📌 **DNS: "a mãe das mães"**
>
> - É o serviço que, quando falha, **a Internet "pára"**: se há um ataque grande ao DNS é quase como cortar uma parte da Internet, porque os nomes deixam de ter significado.
> - Exemplo da aula (CORE): num sistema sem DNS a funcionar, `ping n1` não resulta, mas pelo IP da máquina já resultaria.


---

## 2. DNS: visão geral (Slides 1 a 3)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("tem muitos tipos de records na base"; slide 3 – diagrama)

- Mecanismo de **nomeação de recursos** na rede: máquinas, domínios, serviços, etc.
- Não guarda só nomes e endereços: também o tipo de computador e SO (`HINFO`), a lista de serviços (`WKS`), aliases (`CNAME`), servidores de mail (`MX`), servidores de nomes (`NS`)…
- É uma **base de dados distribuída** com um espaço de nomes **hierárquico** (uma árvore). Cada servidor de nomes mantém a base de dados de uma **zona** (uma parte da árvore).
- O serviço usa **UDP ou TCP, consoante a tarefa**: **UDP** para perguntas simples (ex.: "qual é o IP da máquina A?") e **TCP** para transferências de base de dados (transferência de zona).
- A árvore tem a **raiz** (".") no topo, depois os domínios de topo (`pt`, `com`, `edu`, `org`, `arpa`…) e por baixo as organizações (ex.: `uminho.pt`).

```mermaid
flowchart TD
  R["raiz (.)"] --> PT["pt"]
  R --> COM["com"]
  R --> ARPA["arpa"]
  PT --> UM["uminho.pt<br/>domínio: SOA, NS, MX"]
  UM --> DI["di.uminho.pt"]
  DI --> SH["shiva.di.uminho.pt<br/>máquina: A, HINFO, CNAME, WKS"]
  ARPA --> IA["in-addr.arpa"]
  IA --> A193["193"] --> A136["136"] --> A16["16"] --> A250["250<br/>PTR"]
```
*Esquema: árvore DNS: nomes (esquerda) e mapeamento inverso por IP (in-addr.arpa, direita), baseado no slide 3*

> 📌 **Registos de domínio vs registos de máquina (slide 3)**
>
> - Há registos para perguntar sobre **domínios** (`SOA`, `NS`, `MX`) e registos para perguntar sobre **máquinas** (`A`, `AAAA`, `HINFO`, `CNAME`, `WKS`). O `PTR` fica na árvore inversa.
> - Isto é a base da armadilha de V/F da secção 6.

> 📑 **Slide 3** – Árvore do DNS com os tipos de registo em cada nível *(LCC-SCR-7.pdf, pág. 4 do PDF)*


---

## 3. Nomes, domínios e redes (Slides 4 e 5)

> 🔥 **Enfatizado pela professora** — aula (o nome traduz a árvore; "www.youtube.com") + apontamentos (máquina vs domínio)

- Um nome **absoluto** (*Fully Qualified Domain Name*, FQDN) **termina com "."** (o ponto é a raiz). Ex.: `www.ripe.net.`
- O nome lê-se **da direita para a esquerda** na árvore: em `www.youtube.com`, `com` é o domínio de topo, `youtube` está pendurado em `com` e `www` está pendurado em `youtube`.
- Nos teus apontamentos: em `marco.uminho.pt`, **`marco` é a máquina** e **`uminho.pt` é o domínio**.
- Não há uma relação direta entre **domínio de nomes** e **rede IP**. No slide 4: `dns.uminho.pt` (193.137.16.75), `marco.uminho.pt` (193.136.9.240) e `shiva.di.uminho.pt` (193.136.19.19) estão em redes diferentes, mas fazem parte da mesma árvore de nomes. Por isso existe uma árvore paralela para IPs (secção 9).
- Para uma correta **delegação de autoridades**, os `NS` do domínio devem constar também no **domínio superior** (slide 4).


### Configuração do cliente (Slide 5)

- Ficheiro `/etc/resolv.conf`: `domain di.uminho.pt` (domínio por defeito, que a máquina acrescenta se escreveres só o nome curto) e `nameserver 193.136.9.240` (o servidor de nomes por defeito, a quem a máquina faz as perguntas).
- Esse servidor por defeito pode nem ter base de dados nenhuma (ver *caching-only*, secção 4): limita-se a perguntar a outros.


---

## 4. Tipos de servidores e zonas (Slide 6)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("domínio → 1 servidor primário, 1 servidor secundário")

| Tipo | O que é |
|---|---|
| **Primário** | Carrega a base de dados **do disco** (é o original). Só existe **um por zona**. O primário da raiz chama-se *root server*. **O administrador só altera a base de dados no primário.** |
| **Secundário** | Tem **autoridade** sobre a zona, tal como o primário, mas obtém tudo **do primário** por **transferência de zona**. É uma cópia. |
| **Caching-only** | Não tem dados autoritativos de nenhuma zona. Responde a *queries* **reencaminhando-as** para outros servidores e **guardando as respostas em cache** (também se chama *forward-caching server*). |

- Cada zona deve ter **pelo menos um primário e um secundário**, acessíveis de dentro e de fora do domínio, **de preferência em redes distintas** (se uma ligação falhar e isolar uma rede, há sempre um de reserva).
- Quanto mais importante o domínio, mais servidores respondem por ele. A **raiz** tem muitos. Analogia da professora: em Braga há um tribunal mas várias repartições de Finanças, porque é lá que vai toda a gente.
- A **raiz também é um domínio** (o ponto). Não tem a base de dados de tudo: conhece os servidores de nomes dos domínios **imediatamente abaixo**, e esses conhecem os dos seus subdomínios.
- Se o primário ficar desligado demasiado tempo, o secundário só responde durante algum tempo e depois deixa de responder (ver *expire*, secção 5).

> 📑 **Slide 6** – Três tipos de servidores de nomes: primários, secundários e caching-only *(LCC-SCR-7.pdf, pág. 7 do PDF)*


---

## 5. Atualização dos secundários e o registo SOA (Slides 7 e 10)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("Slide 7 – como funcionam os servidores secundários"; "Slide 10 – exemplo base de dados de um domínio")

- São os **secundários** que, de tempos a tempos (*refresh*), **contactam o primário** (e não o contrário).
- Fazem uma *query* do tipo **SOA** e comparam o **serial number**. Se o número de série **mudou**, pedem uma **transferência total da zona** (**AXFR**). Se não mudou, ignoram.
- Quando o administrador altera a base de dados do primário, tem de **aumentar o serial** (ex.: 2001061501 → 2001061502). Se se esquecer, os secundários não percebem que mudou.
- Todos os parâmetros da transferência estão no **SOA** (responsabilidade do primário).

```mermaid
sequenceDiagram
  participant S as Servidor secundário
  participant P as Servidor primário
  S->>P: query SOA (de tempos a tempos, refresh)
  P-->>S: SOA com o serial number
  Note over S: o serial mudou?
  S->>P: pedido AXFR (transferência total da zona, via TCP)
  P-->>S: toda a base de dados da zona
```
*Esquema: como um secundário se mantém atualizado*


### Exemplo de uma zona: ripe.net (Slide 10)

| Campo do SOA | Valor | Significado |
|---|---|---|
| Servidor primário | ns.ripe.net. | Máquina que é o primário do domínio |
| Administrador | olaf.ripe.net. (= olaf@ripe.net) | Email do administrador |
| Serial | 2001061501 | Número de versão: sobe sempre que a base de dados muda |
| Refresh | 43200 s = 12 horas | De quanto em quanto tempo o secundário vai ver se mudou |
| Retry | 14400 s = 4 horas | Se não conseguir contactar o primário, tenta outra vez passado este tempo |
| Expire | 345600 s = 4 dias | Se continuar sem conseguir, a base de dados **expira** e o secundário **deixa de responder** |
| Negative cache | 7200 s = 2 horas | Tempo que as **respostas negativas** ficam em cache |

No mesmo exemplo há dois registos `NS` (`ns.ripe.net.` e `ns.eu.net.`) e registos `A` (`pinkje.ripe.net.` → 193.0.1.162 e `host25.ripe.net.` → 193.0.3.25). No slide 7 há outro SOA, `di.uminho.pt`, com a mesma ordem de valores: serial 2011122201 e 28800 7200 604800 43200.

> 📑 **Slide 7** – Atualização dos secundários: query SOA, serial number e AXFR *(LCC-SCR-7.pdf, pág. 8 do PDF)*

> 📑 **Slide 10** – Exemplo de RRs de uma zona (ripe.net): SOA, NS e A *(LCC-SCR-7.pdf, pág. 11 do PDF)*


---

## 6. Resource Records: o que se pergunta ao DNS (Slides 8 e 9)

> 🔥 **Enfatizado pela professora** — aula (explicou um a um o que cada tipo pergunta) + apontamentos

A base de dados do DNS é feita de **Resource Records (RR)**. Cada RR tem a forma **nome, TTL, classe, tipo, rdata**: o *TTL* é o nº de segundos que o registo pode ficar em cache como válido, a *classe* é `IN` (Internet), o *tipo* é `SOA`, `NS`, `MX`… e o *rdata* depende do tipo.

| Tipo | O que responde | O nome da pergunta é… |
|---|---|---|
| **SOA** | Início da zona e os seus parâmetros; identifica o **primário** | **domínio** |
| **NS** | Os **servidores de nomes** do domínio (não é só "o principal") | **domínio** |
| **MX** | Os **servidores de mail** do domínio. Quando há dois ou mais, o de **menor valor de preferência** é o mais prioritário | **domínio** |
| **A** | Endereço **IPv4** da máquina | **máquina** |
| **AAAA** | Endereço **IPv6** da máquina | **máquina** |
| **HINFO** | Informação adicional: **CPU e SO** da máquina | **máquina** |
| **CNAME** | **Nome alternativo** (alias) da máquina | **máquina** |
| **WKS** | **Serviços** (portas) que a máquina presta | **máquina** |
| **PTR** | Dado o **IP**, devolve o **nome** (mapeamento inverso) | IP invertido em `in-addr.arpa` |

> ⚠️ **Armadilha que a professora avisou que vai pôr no teste**
>
> - A professora disse que "faz cair em tentação" no teste com **o tipo de registo vs o tipo de nome** (máquina ou domínio).
> - Nos apontamentos: pergunta do tipo "**A uminho.pt** pretende saber o IP do `uminho.pt`?" → **não poderia ser**: `A` pergunta por uma **máquina** e `uminho.pt` é um **domínio**.
> - Regra: `SOA`, `NS` e `MX` levam um **domínio**; `A`, `AAAA`, `HINFO`, `CNAME` e `WKS` levam uma **máquina**.
> - Exceção (rara): um nome pode ser ao mesmo tempo domínio e máquina. A professora admitiu que acontece, mas só em casos excecionais.

| Pergunta | Faz sentido? | Porquê |
|---|---|---|
| `A marco.uminho.pt` | Sim | `marco` é uma máquina |
| `A uminho.pt` | Não | `uminho.pt` é um domínio |
| `MX uminho.pt` | Sim | Servidores de mail do domínio |
| `MX marco.uminho.pt` | Não | `marco.uminho.pt` é uma máquina |
| `NS uminho.pt` | Sim | Servidores de nomes do domínio |
| `SOA uminho.pt` | Sim | Primário e parâmetros da zona |

Tudo o que conheces e tratas por nome (incluindo o GitHub, por exemplo) tem de estar registado no DNS. A tua ficha prática consiste, em boa parte, em navegar por estes registos.

> 📑 **Slide 9** – Exemplos de RR: SOA, NS, MX, A, AAAA, HINFO, PTR, CNAME e WKS *(LCC-SCR-7.pdf, pág. 10 do PDF)*


---

## 7. Modo de funcionamento: recursivo vs iterativo, e respostas autoritativas (Slides 11 e 12)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("Quando perguntamos a um servidor de cache… / a resposta é autoritativa")

Quando o servidor de nomes por defeito **não tem a resposta**, pode agir de duas formas:

|  | Modo recursivo | Modo iterativo |
|---|---|---|
| O que faz o servidor | Contacta **ele próprio** outros servidores, até obter uma resposta para devolver ao cliente | Devolve ao cliente **referências** (`NS`) a servidores que podem responder |
| Quem faz o trabalho | O **servidor** | O **resolver do cliente** reformula a query a um desses servidores |
| Resposta ao cliente | Sempre a resposta final | "Pergunta a este(s)" |

No slide 12 (www.ripe.net): o *resolver* pergunta ao **caching forwarder (recursivo)**, que depois pergunta ao *root server*, ao servidor de `net` e ao servidor de `ripe`, e cada um responde com uma lista de a quem perguntar a seguir ("send list"). A resposta final fica **em cache** ("add to cache").

> ⚠️ **Pergunta da ficha prática (a professora lê-a e responde na aula)**
>
> - **Resposta autoritativa**: vem de um servidor que **tem a base de dados da zona** (o **primário** ou um **secundário**).
> - **Resposta não autoritativa**: vem de um servidor de **cache** que foi buscar a resposta a outro e que **não tem a base de dados** da zona. "Aqui está a resposta, mas eu não sou autoridade."

> 📑 **Slide 11** – Modo recursivo e modo iterativo *(LCC-SCR-7.pdf, pág. 12 do PDF)*

> 📑 **Slide 12** – Resolução de uma query com caching forwarder: www.ripe.net *(LCC-SCR-7.pdf, pág. 13 do PDF)*


---

## 8. Resolução passo a passo e caching (Slides 13 a 26)

> 🔥 **Enfatizado pela professora** — aula (explicou o passo a passo com o ping) + apontamentos ("Questão: qual o IP do www.ripe.net?")

Os slides 13 a 26 (em inglês, da Nominum) mostram uma resolução completa. O exemplo: a máquina `annie` faz `ping www.nominum.com`, e o seu servidor de nomes por defeito é o `dakota`. **O ping invoca o DNS sozinho**, sem tu perguntares.

```mermaid
sequenceDiagram
  participant C as annie (cliente)
  participant D as dakota (servidor por defeito)
  participant R as root server
  participant T as servidor .com
  participant N as ns1.sanjose (nominum.com)
  C->>D: Qual o IP de www.nominum.com?
  D->>R: Qual o IP de www.nominum.com?
  R-->>D: Referral: servidores de .com
  D->>T: Qual o IP de www.nominum.com?
  T-->>D: Referral: servidores de nominum.com
  D->>N: Qual o IP de www.nominum.com?
  N-->>D: IP de www.nominum.com (resposta autoritativa)
  D-->>C: IP de www.nominum.com
```
*Esquema: primeira resolução (slides 14 a 21): o dakota pergunta de cima para baixo na árvore*

- O `dakota` não sabe, pergunta à **raiz**. A raiz não tem a resposta, mas devolve a lista dos servidores de `com`: isto chama-se **referral** ("pergunta a um destes").
- O `dakota` pergunta a um servidor de `com`, que devolve os servidores de `nominum.com`. Pergunta a um deles (`ns1.sanjose`), que **tem a base de dados** e responde com o IP.
- O `dakota` devolve a resposta ao `annie` e **guarda tudo em cache**.


### Caching (Slides 22 a 26)

Depois da primeira *query*, o `dakota` ficou a conhecer: os nomes e IPs dos servidores de `com`, os nomes e IPs dos servidores de `nominum.com` e o IP de `www.nominum.com`.

```mermaid
sequenceDiagram
  participant C as annie
  participant D as dakota (cache)
  participant N as ns1.sanjose (nominum.com)
  C->>D: Qual o IP de ftp.nominum.com?
  Note over D: já tenho em cache o NS de nominum.com
  D->>N: Qual o IP de ftp.nominum.com?
  N-->>D: IP de ftp.nominum.com
  D-->>C: IP de ftp.nominum.com
```
*Esquema: segunda resolução (slides 23 a 26): vai direto ao servidor certo, sem passar pela raiz*

- Ao fazer `ping ftp.nominum.com`, **não se repete tudo**: o `dakota` já tem em cache o `NS` de `nominum.com` e pergunta **diretamente** a esse servidor, **sem ir à raiz**.
- No pior caso, quando o servidor por defeito não sabe nada, vai à **raiz** e esta, ramo a ramo, indica quem tem a base de dados. É a "navegação na árvore".
- O tempo que cada registo fica em cache é dado pelo **TTL** do registo; as respostas negativas ficam o tempo do *negative cache* do SOA.


---

## 9. DNS inverso: do IP para o nome (Slide 3 e registo PTR)

> 🔥 **Enfatizado pela professora** — aula

- Para além da árvore de nomes, existe uma **árvore paralela** organizada por **IP**: `in-addr.arpa`. É a **subárvore de mapeamento inverso** do slide 3.
- Serve para quando a pergunta é **dado o IP, qual é o nome?**. Usa-se o registo **PTR**.
- O IP é **invertido** na pesquisa. Exemplo da aula: o IP `193.136.16.250` pesquisa-se como **`250.16.136.193.in-addr.arpa`**.
- Também esta árvore tem domínios (`193.in-addr.arpa`, `136.193.in-addr.arpa`…) e, por isso, servidores primários e secundários para cada um.
- Não tem de haver correspondência completa entre redes e domínios, e é por isso que a árvore é duplicada.


---

## 10. DHCP (Slides 27 a 32)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("DHCP (slide 28) + slide 30")

- **Dynamic Host Configuration Protocol** (RFCs 2131, 2132 e 1534). Baseado no **BOOTP** (mensagens com formato idêntico, compatível com clientes BOOTP).
- Faz a **atribuição automática de endereços IP** aos dispositivos da rede, conforme necessário. Evita a configuração manual e favorece a **mobilidade**.
- Um servidor DHCP faz **duas funções** (slide 28): **alocar** endereços (temporária ou permanentemente) e **entregar parâmetros de configuração** (gateway, máscara, servidor de DNS…).
- Na aula: "abro o portátil e já tenho o IP, o meu gateway/router e até o servidor de DNS que vou usar".

> 📑 **Slide 28** – DHCP: duas funções e endereços usados na interação *(LCC-SCR-7.pdf, pág. 29 do PDF)*


### Interação (Slides 28 e 29)

- Se **não tem IP**, o cliente envia um pedido em **broadcast** com **destino 255.255.255.255** (broadcast limitado à própria rede) e **origem 0.0.0.0**.
- Se **já tem IP** (ex.: para renovar), usa o endereço do servidor como destino e o seu como origem (**unicast**).
- O servidor responde ao cliente com o **IP**, o **gateway por defeito**, a **máscara** (e, se configurado, o servidor de DNS).

```mermaid
sequenceDiagram
  participant C as Cliente Argon (MAC 00:a0:24:71:e4:44)
  participant S as Servidor DHCP
  C->>S: DHCP Request em broadcast (destino 255.255.255.255, origem 0.0.0.0)
  S->>C: DHCP Response: IP 128.143.137.144, gateway 128.143.137.1, máscara 255.255.0.0
```
*Esquema: interação DHCP simplificada (slide 29)*

> 📑 **Slide 29** – Interação DHCP (simplificada): pedido em broadcast e resposta com IP, gateway e máscara *(LCC-SCR-7.pdf, pág. 30 do PDF)*


### Três mecanismos de alocação (Slide 30)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("slide 30")

| Mecanismo | Como funciona | Ao fim do tempo |
|---|---|---|
| **Manual** | O servidor está pré-configurado para dar **sempre o mesmo IP** (definido pelo administrador) a um host: ligação **MAC → IP** | O IP fica guardado para esse host |
| **Dinâmica** | O servidor escolhe um endereço da **pool** e atribui-o por um **período limitado** (*lease*) | Se o cliente não renovar, o IP **fica livre** para outro. **É o único mecanismo que permite reutilizar automaticamente endereços libertados** |
| **Automática** | O servidor escolhe um endereço da pool e atribui-o de forma **permanente**, sem andar a renovar leases | O IP fica guardado para esse host |

- Alguns servidores DHCP interagem com servidores **DDNS** (*Dynamic DNS*) para **registar dinamicamente** os nomes dos seus clientes. A professora disse que, em regra, as máquinas de clientes não precisam de estar registadas no DNS (não são serviços).
- **Lease** (slide 31): intervalo de tempo durante o qual um cliente usa um endereço. Se precisar, o cliente tem de **pedir o prolongamento**, senão o lease **expira**. Um servidor só reutiliza um endereço libertado **depois de esgotar, sequencialmente, todos os restantes** da pool.

> 📑 **Slide 30** – Três mecanismos de alocação: manual, dinâmica e automática *(LCC-SCR-7.pdf, pág. 31 do PDF)*


### Tipos de mensagem (Slide 32)

> 📄 **Só no slide (a professora passou depressa)** — basta saber que existem oito mensagens

| Valor | Mensagem | Função (complemento meu, não está nos slides) |
|---|---|---|
| 1 | DHCPDISCOVER | O cliente procura servidores DHCP |
| 2 | DHCPOFFER | O servidor propõe um endereço |
| 3 | DHCPREQUEST | O cliente pede/aceita o endereço (também usado para renovar) |
| 4 | DHCPDECLINE | O cliente recusa o endereço |
| 5 | DHCPACK | O servidor confirma e atribui |
| 6 | DHCPNAK | O servidor recusa o pedido |
| 7 | DHCPRELEASE | O cliente liberta o endereço |
| 8 | DHCPINFORM | O cliente já tem IP e só pede parâmetros |


---

## 11. NAT (Slides 33 a 40)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("NAT (slide 33), slide 34, slide 36, slide 39" e "+ diagrama para fazer tabela")


### O problema e a ideia (Slides 33 a 35)

- **Network Address Translation** (RFC 1631): mapeia os endereços IP de **redes privadas** em endereços IP da Internet.
- Permite aos hosts da rede privada **partilhar a ligação à Internet** e **abranda o esgotamento dos endereços IPv4**.
- Um **IP privado não pode ir para a Internet** tal como está: só tem significado **na rede local** e **não é único**. Duas redes diferentes podem ter exatamente os mesmos endereços (slide 34: H1 e H3 têm ambos 10.0.1.2).
- O NAT corre nos **routers de fronteira** (periferia da rede) que ligam as redes privadas à Internet, e substitui o IP (e eventualmente a porta) de um pacote por outro utilizável na rede pública.

| Classe | Gama de endereços privados (RFC 1597) |
|---|---|
| A | 10.0.0.0 – 10.255.255.255 |
| B | 172.16.0.0 – 172.31.255.255 |
| C | 192.168.0.0 – 192.168.255.255 |

> 📑 **Slide 34** – Endereços privados: duas redes privadas com os mesmos endereços ligadas à Internet *(LCC-SCR-7.pdf, pág. 35 do PDF)*


### Operação básica do NAT (Slide 36)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("slide 36")

- O dispositivo NAT tem uma **tabela de conversão de endereços** (privado ↔ público).
- O pedido sai com **IP privado**; o NAT **troca o IP de origem** pelo público consultando a tabela e o pedido segue para a Internet.
- Quando a **resposta** volta, o NAT consulta a tabela, **volta a pôr o IP privado** como destino e entrega à máquina.

```mermaid
sequenceDiagram
  participant H1 as H1 (privado 10.0.1.2)
  participant N as Dispositivo NAT
  participant H5 as H5 (público 213.168.112.3)
  H1->>N: Origem 10.0.1.2, Destino 213.168.112.3
  Note over N: tabela: 10.0.1.2 ↔ 128.143.71.21
  N->>H5: Origem 128.143.71.21, Destino 213.168.112.3
  H5->>N: Origem 213.168.112.3, Destino 128.143.71.21
  N->>H1: Origem 213.168.112.3, Destino 10.0.1.2
```
*Esquema: NAT básico (slide 36)*

> 📑 **Slide 36** – Operação básica do NAT: tabela de conversão e troca dos endereços de origem e destino *(LCC-SCR-7.pdf, pág. 37 do PDF)*


### Pooling de endereços (Slide 37)

> 📄 **Só no slide (a professora passou depressa)**

- O NAT gere uma **pool de endereços públicos**. Quando um host privado envia um datagrama para a rede pública, o NAT **escolhe um IP público** e **associa-o** a esse host.
- Se esse endereço público **não for usado durante um tempo pré-definido**, é **devolvido à pool**.
- Problema: se muitas máquinas privadas comunicarem ao mesmo tempo, é preciso **um IP público para cada**.


### IP masquerading / NAPT / PAT (Slides 38 e 39)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("slide 39"; foi a parte que explicou com mais cuidado)

- Também chamado **Network Address and Port Translation (NAPT)** ou **Port Address Translation (PAT)**.
- Permite que **um único IP público** seja mapeado para **vários hosts** da rede privada.
- O NAT **modifica também o número de porta** do tráfego de saída. A tabela passa a usar **IP + porta**, e essa combinação identifica quem fez o pedido.
- A resposta chega ao IP público e à porta traduzida; o NAT consulta a tabela e entrega ao IP privado e porta originais.
- A porta escolhida pelo NAT é arbitrária ("2100? não interessa"): a máquina de destino responde para essa porta e o NAT converte de volta.

| Endereço privado / porta | Endereço público / porta |
|---|---|
| 10.0.1.2 / 2001 | 128.143.71.21 / 2100 |
| 10.0.1.3 / 3020 | 128.143.71.21 / 4444 |

```mermaid
sequenceDiagram
  participant H1 as H1 (10.0.1.2)
  participant H2 as H2 (10.0.1.3)
  participant N as NAT (IP público 128.143.71.21)
  participant I as Internet
  H1->>N: Origem 10.0.1.2, porta 2001
  N->>I: Origem 128.143.71.21, porta 2100
  H2->>N: Origem 10.0.1.3, porta 3020
  N->>I: Origem 128.143.71.21, porta 4444
  Note over N: 10.0.1.2/2001 ↔ 128.143.71.21/2100 e 10.0.1.3/3020 ↔ 128.143.71.21/4444
```
*Esquema: IP masquerading (slide 39): um só IP público, portas diferentes*

> 💡 **Pormenor do slide 39**
> Na caixa do segundo pedido de saída, o slide escreve "Destination = 4444". É um lapso do slide: o 4444 é a **porta de origem** traduzida (como mostra a tabela).

> 📑 **Slide 39** – IP masquerading: tabela IP/porta privado ↔ IP/porta público *(LCC-SCR-7.pdf, pág. 40 do PDF)*


### Considerações: desempenho (Slide 40)

> 🔥 **Enfatizado pela professora** — aula

- Mudar o **endereço IP** obriga o NAT a **recalcular o checksum do cabeçalho IP**.
- Mudar o **número de porta** obriga a **recalcular o checksum TCP**.
- É a desvantagem do modelo com portas. A professora disse que é uma computação rápida.

> 📌 **Diagrama para fazer a tabela**
> Nos apontamentos escreveste "+ Diagrama para fazer tabela". Interpretei como: treina **preencher a tabela de tradução a partir do diagrama** dos slides 36 e 39 (privado → público, com e sem portas). Confirma com a professora se é isso que ela quis dizer.


---

## 12. Cola rápida: o essencial do Capítulo 6

| Tema | Facto a decorar |
|---|---|
| DNS | Traduz nomes em IPs (e vice-versa). Base de dados **distribuída** e **hierárquica**. Usa **UDP** (perguntas) e **TCP** (transferência de zona) |
| Servidores | Primário (original, 1 por zona) · secundário (cópia, por transferência de zona) · caching-only (sem dados autoritativos) |
| Atualização | O secundário pergunta SOA ao primário, compara o **serial** e, se mudou, faz **AXFR** |
| SOA (ripe.net) | Refresh 12 h · Retry 4 h · Expire 4 dias · Negative cache 2 h |
| Registos de domínio | `SOA`, `NS`, `MX` (a pergunta leva um **domínio**) |
| Registos de máquina | `A` (IPv4), `AAAA` (IPv6), `HINFO`, `CNAME`, `WKS` (a pergunta leva uma **máquina**) |
| PTR | IP → nome, na árvore `in-addr.arpa` (IP invertido) |
| Recursivo vs iterativo | Recursivo: o servidor vai buscar a resposta. Iterativo: devolve referências e o cliente pergunta |
| Autoritativa | Resposta do primário ou de um secundário da zona. Da cache = **não autoritativa** |
| Cache | Guarda NS e IPs, por isso a 2.ª pergunta não passa pela raiz |
| DHCP | Atribui IP, gateway, máscara e DNS. Cliente sem IP: **broadcast** (destino 255.255.255.255, origem 0.0.0.0) |
| DHCP: alocação | Manual (MAC→IP fixo) · **dinâmica** (pool + lease, a única que reaproveita IPs) · automática (permanente) |
| NAT | Troca IPs privados por públicos com uma **tabela**. Corre no router de fronteira |
| NAPT / PAT | **Um IP público**, vários hosts, distinguidos pela **porta**. Tabela com IP+porta |
| NAT: custo | Recalcular o checksum **IP** e o checksum **TCP** |
| IPs privados | 10.0.0.0/8 · 172.16.0.0–172.31.255.255 · 192.168.0.0/16. Não são únicos na Internet |


---

## 13. Afirmações-tipo de Verdadeiro/Falso (Cap. 6)

As duas primeiras vieram da professora (a primeira dos teus apontamentos e da aula, a segunda da ficha prática, que ela leu na aula). As restantes são sugestões minhas, construídas a partir da matéria, para treinares.

| Afirmação | V/F | Porquê | Origem |
|---|---|---|---|
| Uma pergunta "A uminho.pt" pede o IP do domínio `uminho.pt` | **F** | `A` pergunta por uma máquina; `uminho.pt` é um domínio | Professora |
| A resposta de um servidor de cache é autoritativa | **F** | Só é autoritativa se vier de quem tem a base de dados da zona | Professora |
| O DNS usa apenas UDP | **F** | UDP para perguntas, TCP para transferência de zona | Sugestão |
| O administrador altera a base de dados em qualquer servidor secundário | **F** | Só se altera no primário; os secundários copiam | Sugestão |
| Os secundários contactam o primário e, se o serial mudou, pedem a zona toda | **V** | Query SOA e depois AXFR | Sugestão |
| O primário e os secundários devem estar, de preferência, na mesma rede | **F** | De preferência em redes distintas | Sugestão |
| A raiz tem a base de dados de todos os nomes | **F** | Só conhece os servidores de nomes dos domínios abaixo (referral) | Sugestão |
| No modo iterativo o servidor devolve referências a outros servidores | **V** | Slide 11 | Sugestão |
| O registo PTR devolve o IP a partir do nome | **F** | Devolve o nome a partir do IP | Sugestão |
| Existem domínios e servidores para a árvore in-addr.arpa | **V** | É a árvore do mapeamento inverso | Sugestão |
| Um cliente DHCP sem IP envia o pedido para 255.255.255.255 com origem 0.0.0.0 | **V** | Slide 28 | Sugestão |
| Na alocação automática do DHCP o endereço é reaproveitado quando o lease acaba | **F** | É permanente. A dinâmica é que usa lease | Sugestão |
| Os endereços privados são únicos em toda a Internet | **F** | Redes diferentes podem usar os mesmos | Sugestão |
| Com NAPT/PAT, um único IP público serve vários hosts privados | **V** | São distinguidos pela porta | Sugestão |
| O NAT com portas obriga a recalcular o checksum do IP e o do TCP | **V** | Slide 40 | Sugestão |
