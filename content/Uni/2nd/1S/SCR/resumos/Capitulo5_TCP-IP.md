# Capítulo 5 – Protocolo TCP/IP (Camada de Transporte)

Resumo para estudo, feito a partir dos slides `LCC-SCR-6.pdf` (29 slides), da transcrição da aula de 11/12/2026 e dos teus apontamentos. O número do slide é o mesmo que está impresso no canto de cada slide.

| Marca | Significado |
|---|---|
| 🔥 | Enfatizado pela professora |
| ✍️ | Só nos teus apontamentos |
| 📄 | Só no slide (a professora passou depressa) |
| ⚪ | Não sai no teste |
| 📑 | Ligação ao slide correspondente |
| ⚠️ | Armadilha / pergunta típica de Verdadeiro-Falso |

> 🎯 **Só sai até ao slide 17 no teste**
> Está nos teus apontamentos e a professora disse-o na aula: tudo o que vem depois do fim do TCP (slide 17) **não sai**. Os slides 18–29 estão no fim, só para leitura rápida.


---

## 1. Camada de transporte: onde estamos e a quem se entrega (Slide 2)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("Porta = qual a aplicação a quem tem de entregar no destino")

A camada de transporte (**camada 4**) fica entre as aplicações (camada 5) e o IP (camada 3). Há dois protocolos de transporte principais: **UDP** e **TCP**.

| Camada | Campo que diz a quem entregar | Exemplos |
|---|---|---|
| 2 – Ethernet / MAC | `Type` (Ethertype) | 0x0800 = IP |
| 3 – IP | `Protocol` (ficheiro `/etc/protocols`) | 6 = TCP, 17 = UDP |
| 4 – Transporte | **Porta** (ficheiro `/etc/services`) | TCP: SSH 22, FTP 21, HTTP 80. UDP: DNS 53, TFTP 69 |

Foi assim que a professora resumiu: na camada Ethernet era o *type*, na camada IP era o *protocol* e na camada de transporte são as **portas**. É a chamada **desmultiplexagem**: no destino, o IP sobe ao protocolo de transporte certo e este olha para a **porta destino** para entregar à aplicação certa.

```mermaid
flowchart LR
  MAC["Camada 2<br/>Ethernet / WiFi"]
  IP["Camada 3<br/>IP"]
  TCP["TCP"]
  UDP["UDP"]
  APP["Aplicações<br/>SSH 22 · FTP 21 · HTTP 80<br/>DNS 53 · TFTP 69"]
  MAC -->|"Type 0x0800 = IP"| IP
  IP -->|"Protocol 6"| TCP
  IP -->|"Protocol 17"| UDP
  TCP -->|"porta destino"| APP
  UDP -->|"porta destino"| APP
```
*Esquema: quem entrega a quem em cada camada (baseado no slide 2)*

> 💡 **IP vs porta (dúvida de um colega, esclarecida na aula)**
> O **IP** serve para **encaminhar até à máquina de destino**. A **porta** serve para **entregar à aplicação certa** dentro dessa máquina, porque podem estar muitas aplicações a correr ao mesmo tempo.

> 📑 **Slide 2** – Pilha TCP/IP: aplicações, portas, TCP/UDP, IP e camada MAC *(LCC-SCR-6.pdf)*


---

## 2. UDP vs TCP: a distinção principal (Slide 3)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("A saber – slide 3", "Verdadeiras e Falsas TCP/UDP")

> ⚠️ **Vai sair em Verdadeiro/Falso**
> A professora disse que **de certeza** sai nas verdadeiras e falsas uma mistura de características de TCP e UDP. Por isso, memoriza a tabela abaixo.

|  | UDP | TCP |
|---|---|---|
| Natureza | Protocolo **simples**: só faz a interface com as aplicações | Protocolo **complexo**, cheio de funções |
| Fiabilidade | **Não fiável** | **Fiável**: retransmite o que se perde e entrega tudo certinho e em sequência |
| Conexão | **Sem conexão** (orientado ao datagrama) | **Orientado à conexão** (circuito virtual) |
| Cabeçalho | Pequeno: **8 bytes** | Grande: **mínimo 20 bytes**, muitos campos |
| Controlo de erros, fluxo e congestão | Não tem | Tem os três |
| Latência inicial e overhead | Quase nenhum | Há latência (tem de estabelecer a conexão) e mais overhead |
| Quando usar | Tempo real, aplicações interativas, pacotes pequenos, quando não se quer retransmissão | Transferência de **grandes volumes de dados** |
| Exemplos | TFTP, RPC, DNS | FTP, SSH, HTTP |


### "Se o TCP é tão bom, porque não é só ele que trata das aplicações?" (apontamentos)

- O **TCP** usa-se sobretudo para transferir **grandes volumes de dados**: se um segmento se perde, ele sabe, pede a retransmissão e entrega tudo certo e em sequência à aplicação.
- O **UDP** é bom para **tempo real**. O TCP começa por estabelecer uma conexão entre origem e destino (demora tempo = **latência**) e tem um cabeçalho grande (= **overhead**). Para enviar um só pacote, não compensa abrir uma conexão.
- Muitas aplicações são interativas, com pacotes pequenos, ou nem querem retransmissão. Exemplo da professora: se estou a falar e a palavra anterior já passou, não interessa recebê-la fora de tempo.
- Na Internet, o TCP continua a ter a maior parte do **volume** de tráfego (a professora deu a ordem de grandeza de 70–80%), mas o UDP tem muitos mais **fluxos**, pequenos. Cada um tem o seu lugar.
- Se uma aplicação sobre UDP quiser fiabilidade, **implementa-a ela própria** (confirmações, retransmissão). Com TCP não precisa de se preocupar.
- O DNS usa **UDP** para perguntas simples e **TCP** para transferências maiores (Cap. 6).


### Intervalos de portas (Slide 3)

| Intervalo | Tipo | Quem usa |
|---|---|---|
| 0 – 1023 | Reservadas (serviços bem conhecidos) | Servidores: 21, 22, 53, 80… |
| 1024 – 49151 | Registadas | Serviços registados |
| 49152 – 65535 | Dinâmicas | **Clientes**: a porta muda de cada vez ("agora é uma, agora é outra") |

> 📌 **Dos apontamentos**
> Os clientes têm números de porta aleatórios/dinâmicos.

> 📑 **Slide 3** – Funções do UDP e intervalos de portas *(LCC-SCR-6.pdf)*


---

## 3. UDP: cabeçalho e checksum (Slides 4 e 5)

> 🔥 **Enfatizado pela professora** — aula (cabeçalho de 8 bytes) + aula e apontamentos (checksum)

| Bits 0–15 | Bits 16–31 |
|---|---|
| Porta de origem | Porta de destino |
| Comprimento (cabeçalho + dados) | Checksum / controlo de erros (cabeçalho + dados) |

- O cabeçalho tem só **8 bytes** porque apenas tem de identificar as portas, dizer o comprimento e levar o checksum. Depois seguem-se os **dados** (até 64 KB).
- O datagrama UDP vai dentro de um pacote IP (campo Proto = UDP), que vai dentro de uma trama (DA, SA, TF … CRC).

> 📑 **Slide 4** – PDU UDP: portas, comprimento, controlo de erros e dados *(LCC-SCR-6.pdf)*


### Checksum no UDP (Slide 5)

- É o complemento para 1 da soma de grupos de 16 bits e cobre o datagrama completo (cabeçalho e dados). A professora comparou-o a um CRC: faz-se uma conta e, se não bater certo, há erro.
- O cálculo é **facultativo**, mas a verificação é obrigatória (slide).
- **Checksum = 0 significa que o cálculo não foi efetuado.** A professora disse que muitas vezes vem a zero.
- Se o checksum é diferente de 0 e o recetor deteta erro: o datagrama é **descartado**, **não** é enviada mensagem de erro e **não** há retransmissão. Se a aplicação quiser, que dê por isso e faça algo.

> ⚠️ **Pergunta de V/F (aula + apontamentos)**
>
> - "O UDP, como tem campo de checksum, vai poder detetar erros e pedir retransmissão?" → **FALSO.** Deteta o erro, mas só descarta o pacote; não pede retransmissão.
> - "O UDP, com o seu checksum, torna-se um protocolo seguro?" → **FALSO**, pelo mesmo motivo.

> 💡 **Nos apontamentos**
> Escreveste que a professora disse que não é preciso saber muito sobre o checksum (slide 5). Basta saber: **deteta, descarta, não retransmite; zero = não calculado.**

> 📑 **Slide 5** – Controlo de erros (checksum) no UDP *(LCC-SCR-6.pdf)*


### A camada 4 é a primeira camada "fim a fim"

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("só tem interesse na origem e no destino")

- O **IP** está preparado para ir **de salto em salto** até ao destino (tabelas de encaminhamento).
- A camada de transporte só tem interesse **na origem e no destino** (sistemas finais).
- Os routers só precisam de chegar à **camada 3** para encaminhar. Hoje implementam a pilha toda, mas a função de encaminhamento é de nível 3.

```mermaid
flowchart LR
  subgraph A["Host A"]
    direction TB
    A4["Camada 4 (TCP/UDP)"]
    A3["Camada 3 (IP)"]
    A4 --- A3
  end
  subgraph R["Routers (só camada 3)"]
    direction TB
    R1["IP"]
    R2["IP"]
  end
  subgraph B["Host B"]
    direction TB
    B4["Camada 4 (TCP/UDP)"]
    B3["Camada 3 (IP)"]
    B4 --- B3
  end
  A3 --> R1 --> R2 --> B3
  A4 -. "fim a fim" .-> B4
```
*Esquema: o encaminhamento é salto a salto (camada 3), o transporte é fim a fim (camada 4)*


---

## 4. TCP: visão geral (Slides 6 e 7)

> 🔥 **Enfatizado pela professora** — aula + apontamentos

- **Fiável** e **orientado à conexão**: é como estabelecer uma ligação de A para B; o que se manda por ela chega ao destino.
- Cada conexão é identificada pelo par de *sockets* (IP origem : porta origem, IP destino : porta destino). É um **circuito virtual** entre portas de aplicações.
- **Multiplexa** os dados de várias aplicações através do número de porta.
- Faz **controlo de erros, de fluxo e de congestão**.
- É **orientado ao fluxo (stream)** (slide 7): recebe uma sequência de octetos da aplicação, agrupa-os em segmentos e **numera cada octeto**.
- Tem alguma **autonomia**: decide quando envia os dados que recebe da aplicação (também porque controla a congestão: ora abranda, ora acelera).

> 📌 **Cada fluxo é identificado inequivocamente por 5 campos**
>
> - 1) IP origem · 2) IP destino · 3) porta origem · 4) porta destino · 5) protocolo.
> - Não há dois fluxos iguais ao mesmo tempo. No slide 6 aparece o "par de sockets" (os 4 primeiros campos); o 5.º é o protocolo (TCP).

```mermaid
flowchart LR
  TCP["TCP: transporte fiável fim a fim"]
  TCP --> CON["Conexão<br/>3 fases: abrir, dados, fechar"]
  TCP --> ERR["Controlo de erros<br/>ACK + timeout + retransmissão"]
  TCP --> FLX["Controlo de fluxo<br/>janela deslizante, por bytes"]
  TCP --> CNG["Controlo de congestão<br/>não sobrecarregar a rede"]
  TCP --> MUX["Multiplexagem<br/>por número de porta"]
```
*Esquema: funções do TCP (slide 6)*

> 📑 **Slide 6** – Funções do TCP *(LCC-SCR-6.pdf)*


---

## 5. Segmento TCP: cabeçalho e flags (Slides 8, 9 e 10)

> 🔥 **Enfatizado pela professora** — aula ("para efeito de estudo, o que é cada campo") + apontamentos (flags SYN/ACK)

| Campo | Tamanho | Função |
|---|---|---|
| Porta origem / destino | 16 bits cada | Identificam as aplicações na origem e no destino (é a função principal) |
| Número de sequência | 32 bits | Ordem do 1.º octeto de dados do segmento. Se SYN = 1, é o **ISN** (initial sequence number) |
| Número de ACK | 32 bits | Número do octeto **seguinte** que a entidade TCP espera receber |
| Comprimento do cabeçalho | 4 bits | Nº de palavras de 32 bits do cabeçalho |
| Flags | 6 bits (1 por flag) | URG, ACK, PSH, RST, SYN, FIN |
| Janela (abertura da janela) | – | Nº de octetos em trânsito sem confirmação (**controlo de fluxo**) |
| Soma de controlo | 16 bits | Deteção de erros no segmento |
| Apontador de urgência | 16 bits | Somado ao nº de sequência dá o nº do último octeto de dados urgentes |
| Opções | variável | Características opcionais (ex.: **MSS**) |
| Enchimento (padding) | – | Completa o cabeçalho para um múltiplo de 32 bits (as opções têm tamanho variável) |
| Dados | – | Dados TCP transportados |

O cabeçalho TCP tem, no mínimo, **20 octetos** (slide 8).

> 📑 **Slide 8** – Estrutura do segmento TCP (20 octetos + opções) *(LCC-SCR-6.pdf)*


### Flags TCP (Slide 10)

| Flag | Significado |
|---|---|
| **SYN** | Os números de sequência devem ser sincronizados para iniciar uma conexão |
| **ACK** | O número de sequência de confirmação é válido |
| **FIN** | O transmissor terminou o envio de dados |
| **PSH** (push) | O recetor deve passar **imediatamente** os dados à aplicação, sem os reter |
| **RST** | A conexão TCP vai ser reinicializada |
| **URG** | O apontador de urgência é válido |

> 📌 **Slide 10**
> Os segmentos **SYN** e **FIN** consomem um número de sequência.

> 📑 **Slide 10** – Flags TCP *(LCC-SCR-6.pdf)*


---

## 6. Numeração, ACK e retransmissão (Slides 11 e 12)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("se não veio um ACK, por timeout retransmite")

- A **sequenciação** serve para ordenar os dados na chegada. O número de sequência é incrementado pelo nº de **bytes** do campo de dados.
- Cada segmento tem de ser confirmado (ACK), mas um ACK pode confirmar **vários segmentos** (ACK cumulativo).
- O campo ACK indica o **próximo byte** que o recetor espera receber. Pode viajar nos segmentos de dados do outro sentido (*piggyback*).
- Cada sistema final mantém a sua própria numeração: 0 .. 2^32 − 1. O ISN não começa em 0.
- **Nº de ACK = nº de sequência + bytes de dados recebidos = próximo byte a receber.** Exemplo do slide 12: dados de 200 bytes com Seq = 203 → ACK = 403.

|  | Camada 2 (janela deslizante) | TCP (janela deslizante) |
|---|---|---|
| Unidade numerada | Trama | **Byte** |
| O que o recetor diz | "Recebi bem até à trama X, estou à espera da Y" | "Já recebi bem até ao byte x, estou à espera do byte y" |


### Como deteta erros ou falhas na transmissão?

- Se **não veio um ACK**, o emissor retransmite **por timeout**. O destino não precisa de avisar que chegou mal: se não disser que chegou bem, assume-se que chegou mal ao fim de um certo tempo.
- O tempo de espera (timeout) depende de uma estimativa do **RTT** (round-trip time): destino perto → timeout pequeno; destino longe → timeout maior. Senão haveria timeouts sem necessidade. O TCP estima o RTT logo no início e vai-o reavaliando entre envios e ACKs.
- O protocolo define o tempo máximo de vida dos segmentos (**MSL**, slide 11).

> 📑 **Slide 12** – Numeração orientada ao byte: Seq = 203, 200 bytes → ACK = 403 *(LCC-SCR-6.pdf)*


---

## 7. Controlo de fluxo (Slide 13)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("controlo de fluxo = não mandar mais do que o destino é capaz de receber")

> 📌 **Controlo de fluxo**
> **Não mandar mais do que o destino é capaz de receber.**

- Usa **janela deslizante**, tal como na camada 2, mas **por bytes** em vez de por tramas.
- A **janela** é o máximo de bytes que posso enviar sem receber confirmação. É anunciada pelo parceiro no campo "abertura da janela".
- O recetor vai dizendo "já recebi bem até ao byte x" e a janela vai rodando.
- As janelas podem ser **diferentes nos dois sentidos**: cada lado diz quanto está disposto a aceitar.

```mermaid
flowchart LR
  A["100 a 103<br/>enviados e confirmados (ACK)"] --> B["104 a 107<br/>enviados, a aguardar ACK"] --> C["108 a 113<br/>podem ser enviados"] --> D["114 a 117<br/>aguardam transmissão"]
```
*Esquema: as quatro zonas dos bytes no slide 13 (a janela é a caixa sombreada, bytes 104 a 113)*

> 📑 **Slide 13** – Controlo de fluxo baseado na abertura da janela *(LCC-SCR-6.pdf)*


---

## 8. Conexão TCP: aperto de mão e terminação (Slide 14)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("Diagrama – slide 14 (aperto de mão)")

- Três fases: **estabelecer** a conexão, **transferir dados** e **terminar**.
- **3 tramas para arrancar** (flags): **SYN → SYN+ACK → ACK** (*three-way handshake*, "aperto de mão").
- **4 tramas para finalizar**: **FIN → ACK → FIN → ACK** (cada sentido fecha-se separadamente, daí "dupla terminação").
- Cada lado escolhe o seu **ISN** (não começa em 0) e anuncia-o no SYN. O ACK do SYN é "ISN do outro + 1", porque o SYN consome um número.
- **`win` = janela**: não posso mandar mais do que os bytes definidos aí sem confirmação.
- **O ACK tem sempre 1 número acima do que foi enviado** (apontamentos).
- Depois do handshake, o diagrama usa números **relativos** (`ack 1` = ISN + 1).
- **ACK cumulativo**: `ack 2049` confirma tudo até ao byte 2048, ou seja, os dois primeiros segmentos de 1024 bytes. Não é preciso confirmar o 1025 em separado.
- O destino anuncia `win 3072` e pede para **reduzir a janela**: é o controlo de fluxo em ação. As janelas dos dois sentidos podem ser diferentes.
- A notação `1:1025(1024)` quer dizer: bytes 1 a 1024 (1024 bytes de dados); o próximo número é o 1025.
- O `<mss 1024>` anunciado nos SYN é a opção MSS (secção 10), "a funcionar" no diagrama.

```mermaid
sequenceDiagram
  participant A as Cliente A
  participant B as Servidor B
  Note over A,B: Início da conexão (3-way handshake)
  A->>B: SYN seq=131529, win 4096, mss 1024
  B->>A: SYN seq=126409, ack 131530, win 4096, mss 1024
  A->>B: ACK ack 1, win 4096
  Note over A,B: Transferência de dados
  A->>B: PSH 1:1025 (1024 B), ack 1
  A->>B: PSH 1025:2049 (1024 B), ack 1
  A->>B: PSH 2049:3073 (1024 B), ack 1
  B->>A: ACK ack 2049, win 4096
  B->>A: PSH 1:961 (960 B), ack 3073, win 3072
  Note over A,B: Terminação (4 segmentos)
  A->>B: FIN 3073, ack 961, win 4096
  B->>A: ACK ack 3074
  B->>A: FIN 961, ack 3074
  A->>B: ACK ack 962
```
*Esquema: diagrama do slide 14 redesenhado: abertura, dados e terminação*

> 📑 **Slide 14** – Operação do TCP: 3-way handshake, dados e terminação com 4 segmentos *(LCC-SCR-6.pdf)*

> 💡 **Curiosidade da aula**
> A professora referiu que alguns ataques de negação de serviço (DoS/DDoS) exploram a fase de abertura de conexões do TCP. (A transcrição desta parte não está clara, por isso não vale a pena decorar mais do que isto.)


---

## 9. Controlo de congestão (Slides 15 e 16)

> 🔥 **Enfatizado pela professora** — aula + apontamentos ("muito engraçadinho", slide 16; marcaste o minuto 35:40 do áudio)

> 📌 **Controlo de congestão**
> **Não mandar mais do que a rede é capaz de receber/transmitir.**

|  | Controlo de fluxo | Controlo de congestão |
|---|---|---|
| Quem protege | O **destino** | A **rede** |
| Regra | Não mandar mais dados do que a máquina destino é capaz de ler | Não mandar mais dados do que a rede é capaz de transmitir (para não perder pacotes) |
| Janela | Janela anunciada pelo recetor ("abertura da janela") | **Janela de congestão** (*congestion window*), calculada pelo emissor; é mais pequena e "trabalha por baixo" da outra |
| Slides | 13 | 15 e 16 |

A professora repetiu esta diferença várias vezes na aula, por isso é candidata a pergunta de V/F.


### O que faz uma entidade TCP (Slide 15)

- Mantém um **timer por segmento** e regista os instantes de envio e de receção das confirmações para estimar o **RTT** médio.
- Pode tomar a iniciativa de retransmitir.
- Envia até ao máximo permitido pela janela até detetar congestão: **timeout** ou **ACKs duplicados**.


### O algoritmo (Slide 16 + explicação da aula)

1. **Slow start**: a janela cresce de forma **exponencial** (1, 2, 4, 8, 16…) enquanto não há problemas, até um limiar (*ssthresh*).
2. **Congestion avoidance**: a partir do limiar, o crescimento passa a **linear**.
3. **3 ACKs duplicados** (*triple duplicated ACK*): a rede está a ficar sobrecarregada, o TCP baixa a taxa para **metade** (*fast retransmit* e *fast recovery*) e continua em crescimento linear.
4. **Timeout** (perda): assume congestão grave, a janela **volta ao mínimo** e recomeça em slow start, mas o novo limiar é **metade**, por isso já não vai tão alto.

A ideia geral que a professora quer que fique: o TCP podia enviar sempre à mesma taxa, indiferente à rede, mas prefere **sentir a rede** e ajustar a taxa ("se a rede aguenta, abuso; se já estou a abusar, reduzo"). Há muitas versões deste algoritmo; o que interessa é a ideia geral.

```mermaid
stateDiagram-v2
  direction TB
  [*] --> SlowStart
  SlowStart: Slow start (crescimento exponencial)
  CongAvoid: Congestion avoidance (crescimento linear)
  FastRec: Fast retransmit e fast recovery (taxa a metade)
  SlowStart --> CongAvoid: janela atinge o limiar (ssthresh)
  CongAvoid --> FastRec: 3 ACKs duplicados
  FastRec --> CongAvoid: continua linear
  CongAvoid --> SlowStart: timeout (janela ao mínimo, limiar a metade)
  FastRec --> SlowStart: timeout
```
*Esquema: estados do controlo de congestão (slide 16)*

> ⚠️ **Atenção a uma inconsistência no slide 15**
> O último ponto do slide 15 diz "incrementada linearmente (slow start algorithm)". Mas a professora explicou, e o gráfico do slide 16 mostra, que o slow start é **exponencial** e só depois é linear. Estuda pela explicação da aula e pelo slide 16.

> 📑 **Slide 16** – Controlo de congestão: slow start, congestion avoidance, fast retransmit e fast recovery *(LCC-SCR-6.pdf)*


---

## 10. MSS: Maximum Segment Size (Slide 17)

> 🔥 **Enfatizado pela professora** — aula + apontamentos; é o último slide que sai no teste

- É uma **opção TCP** que só aparece nos segmentos **SYN**.
- É o **maior bloco de dados da aplicação** que o TCP enviará na conexão. No início, cada lado pode anunciar ao outro o MSS que espera receber.
- **MSS máximo = MTU da interface − cabeçalho TCP − cabeçalho IP.**
- Sobre Ethernet: 1500 − 20 − 20 = **1460 bytes**. Sobre IEEE 802.3: **1452 bytes** (valores do slide).

> 📌 **Porquê? (aula + apontamentos)**
>
> - Serve para limitar o tamanho dos blocos, para o TCP **não fazer pacotes muito grandes** que o IP depois tem de partir. Exemplo da professora: segmentos de 6000 bytes teriam de ser fragmentados para caberem nos 1500 do Ethernet.
> - É uma instrução ao TCP para **evitar a fragmentação logo na origem**. Pode continuar a haver fragmentação no percurso.

> 📑 **Slide 17** – Maximum Segment Size (MSS) do TCP *(LCC-SCR-6.pdf)*


---

## 11. Cola rápida: números e factos a decorar

| Tema | Valor / facto |
|---|---|
| Portas | Reservadas 0–1023 · registadas 1024–49151 · dinâmicas 49152–65535 (clientes) |
| Cabeçalho UDP | 8 bytes (portas, comprimento, checksum) |
| Cabeçalho TCP | Mínimo 20 octetos |
| Checksum UDP | Deteta e descarta; não retransmite; 0 = não calculado |
| Fluxo identificado por | 5 campos: IP origem, IP destino, porta origem, porta destino, protocolo |
| Abrir / fechar conexão | 3 segmentos (SYN, SYN+ACK, ACK) / 4 segmentos (FIN, ACK, FIN, ACK) |
| Consomem nº de sequência | SYN e FIN |
| Nº de ACK | Próximo byte esperado (seq + bytes recebidos) |
| Controlo de fluxo | Protege o **destino**; janela por bytes |
| Controlo de congestão | Protege a **rede**; slow start exponencial, depois linear; 3 ACKs duplicados → metade; timeout → mínimo |
| MSS | Só nos SYN; Ethernet 1460 B; evita fragmentação na origem |
| Camada 4 | Primeira camada fim a fim; routers só até à camada 3 |


---

## 12. Afirmações-tipo de Verdadeiro/Falso (Cap. 5)

As três primeiras foram dadas pela professora na aula (a primeira está também nos teus apontamentos); as restantes são sugestões minhas, construídas a partir da matéria, para treinares.

| Afirmação | V/F | Porquê | Origem |
|---|---|---|---|
| O UDP, como tem checksum, deteta erros e pede retransmissão | **F** | Só deteta e descarta | Professora |
| O UDP, com o seu checksum, é um protocolo seguro | **F** | Não retransmite nem avisa o emissor | Professora |
| O TCP é melhor que o UDP, por isso devíamos usar só TCP | **F** | Muitas aplicações tiram partido da rapidez e baixa latência do UDP | Professora |
| O UDP é orientado à conexão | **F** | É orientado ao datagrama, sem conexão | Sugestão |
| O cabeçalho UDP tem 8 bytes | **V** | Portas, comprimento e checksum | Sugestão |
| Um checksum UDP a zero indica que não foi calculado | **V** | Slide 5 | Sugestão |
| O controlo de fluxo do TCP funciona por tramas | **F** | Funciona por bytes | Sugestão |
| O nº de ACK indica o último byte recebido | **F** | Indica o próximo byte esperado | Sugestão |
| Para abrir uma conexão TCP trocam-se 3 segmentos e para a fechar 4 | **V** | Slide 14 | Sugestão |
| A opção MSS aparece em todos os segmentos TCP | **F** | Só nos segmentos SYN | Sugestão |
| O controlo de congestão evita sobrecarregar o destino | **F** | Isso é controlo de fluxo; a congestão protege a rede | Sugestão |
| Os routers precisam da camada 4 para encaminhar | **F** | O encaminhamento é de camada 3 | Sugestão |


---

## 13. Slides 18–29: não saem no teste

> ⚪ **Não sai no teste** — a professora disse que daqui até ao final dos slides não sai; ler na diagonal para ter os conceitos

| Slides | Tema | Essencial |
|---|---|---|
| 18–19 | RTP e RTCP | **RTP**: suporte a aplicações adaptativas / tempo real (áudio, vídeo), em unicast ou multicast. Tem um canal de dados + um canal de controlo (**RTCP**, que notifica perdas, atrasos e sincronização). Corre sobre **UDP**. A professora referiu também o QUIC, igualmente sobre UDP. |
| 20–24 | Modelo cliente/servidor | **Cliente**: invocado pelo utilizador, corre localmente, interage de forma ativa, pode contactar vários servidores. **Servidor**: dedicado a um serviço, atende vários clientes, arranca com o sistema, está sempre "à escuta". Cada serviço tem uma porta (ftp 21, ssh 22, smtp 25, http 80, domain 53). Socket = IP:porta. Um servidor pode ser cliente de outro; evitar dependências circulares (A→B→C→A). |
| 25–26 | API de sockets | Interface entre as aplicações e a pilha protocolar (norma de facto, nasceu no Unix BSD). Funções: `socket`, `bind`, `listen`, `accept`, `connect`, `send`/`recv`, `sendto`/`recvfrom`, `close`. |
| 27–29 | Classificação das aplicações | **Elásticas** (ftp, e-mail, http): toleram atrasos e perdas, a preocupação é a integridade dos dados. **Tempo real**: **rígidas/intolerantes** (exigem limites garantidos) vs **adaptativas/tolerantes** (observam e adaptam-se). |

A professora falou ainda, fora dos slides, do modelo *peer-to-peer* (ex.: o Napster) em comparação com o cliente/servidor, e disse que não pergunta sobre isso no teste.
