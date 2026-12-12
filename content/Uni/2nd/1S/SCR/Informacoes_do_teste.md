# Informações e dicas sobre o teste

Feito a partir da transcrição da aula de 11/12/2026 e dos teus apontamentos. Na coluna **Fonte**, "Ambos" quer dizer que a professora o disse e tu o apontaste (é o mais seguro). ❓ marca o que está pouco claro na transcrição e deves confirmar.

> 🎯 **Resumo em 30 segundos**
>
> - O teste sai **sobretudo em Verdadeiro/Falso** na parte teórica (cerca de **8 valores**) e **cada 2 erradas descontam 1 certa**.
> - Há **2 perguntas a mais** do que as que são corrigidas, para poderes escolher.
> - A parte prática traz **1 grupo tirado das práticas**: uma **topologia do CORE** com perguntas do tipo das fichas.
> - Do Cap. 5 só sai **até ao slide 17**. Do Cap. 6 saem **os 3 serviços**: DNS, DHCP e NAT.

---

## 1. Quadro geral

| Tema | O que ficou dito | Fonte |
|---|---|---|
| Como se prepara | As **perguntas feitas nas aulas** são um bom sintoma do que aparece no teste | Ambos |
| Parte teórica | Sai **mais em Verdadeiras e Falsas**. Vale cerca de **8 valores** (na aula: entre 8 e 10, conforme o tamanho do resto do teste; se tiver só 20 perguntas, pode valer um pouco menos) | Ambos ❓ (valor exato) |
| Desconto | **Cada 2 erradas descontam 1 certa** | Ambos |
| Escolha de perguntas | A professora põe **2 perguntas a mais** do que as que vai corrigir. Exemplo dado: 20 corrigidas → 22 no enunciado, e podes dizer "não quero nem esta nem esta" | Ambos |
| Parte prática | **1 grupo tirado das práticas**: topologia de uma prática do CORE, com perguntas do tipo das práticas | Ambos |
| Peso do teste | **60% da nota**, com **nota mínima de 8,0** | Só aula ❓ |
| Cap. 5 (TCP/IP) | Só sai **até ao slide 17** | Ambos |
| Cap. 6 (Serviços de suporte) | Saem **os 3**: DNS, DHCP e NAT | Ambos |
| Surpresas | A professora espera "poucas surpresas" | Só aula |

---

## 2. Pontuação e estratégia nas Verdadeiras e Falsas

- **Penalização:** cada duas respostas erradas anulam uma certa.
- **Responde ao que sabes e ao que achas que sabes.** Deixa em branco o que não sabes mesmo.
- **"Chutar" às cegas não resulta bem**, segundo a professora.
- **Ser demasiado cauteloso também não resulta**: quem responde a muito poucas perguntas também sai prejudicado. (A frase exata está confusa na transcrição, mas a ideia é esta.)
- Aproveita as **2 perguntas extra** para largar as duas em que te sentes menos seguro.
- Pelo exemplo da professora, as armadilhas são afirmações que **misturam características de TCP e UDP** ou de tipos de registo DNS. Lê cada frase até ao fim.

---

## 3. Matéria que sai

| Tema | Notas | Fonte |
|---|---|---|
| **ARP** | Pedido ARP e resposta (apontaste). Na aula: como se faz o pedido ARP **com destino ou sem destino** na mesma rede | Ambos |
| **IP** | Endereçamento. A noção de que **o IP se mantém constante e os MAC variam nos saltos** | Ambos |
| **Subnetting e supernetting** | Sublinhados a verde nos apontamentos. A professora disse que "não é surpresa" e que se pode tirar **100%** se se perceber o que se está a fazer | Ambos |
| **Fragmentação** | Foi dada e entra na matéria avaliada | Só aula |
| **Tabelas de routing** | Sublinhado a verde nos apontamentos. Ligadas ao subnetting, ao supernetting e aos pedidos ARP | Ambos |
| **Última aula** | O exercício que **ligou todas as pontas soltas** (routing + subnetting + supernetting + tabelas + pedidos ARP) | Ambos |
| **Wi-Fi** | Os **endereços usados no Wi-Fi** (se o pacote vai para a rede ou não) | Ambos |
| **Framing** | Apontaste-o na lista da matéria | Só apontamentos |
| **Cap. 5: TCP e UDP** | Sai em V/F, com mistura entre os dois. **Só até ao slide 17** | Ambos |
| **Cap. 6: DNS, DHCP, NAT** | A professora disse que tendem a aparecer sobretudo em V/F. Como **não fizeram exercícios no quadro** sobre estes serviços, o peso deve ser proporcional ❓ | Ambos |
| **Checksums** ❓ | Há uma frase pouco clara a dizer que algo "não costuma ser pedido no desenvolvimento, mas pode entrar nas V/F" com "uma conta rápida". Pode referir-se aos checksums, mas **não é certo** | Só aula ❓ |

---

## 4. Parte prática (desenvolvimento)

- Vem **sempre um grupo tirado das práticas**: coisas que experimentaste nas fichas práticas.
- Será uma **topologia do CORE**, possivelmente de uma prática diferente da que fizeste, com **perguntas como as das fichas práticas**.
- A professora escolhe uma matéria das práticas "ao acaso", por isso **treina todas as fichas**, não só as que te parecem mais prováveis.
- O fio condutor do subnetting, supernetting, routing e ARP é o que costuma ser pedido. Se perceberes o que estás a fazer, dá para tirar a cotação toda.
- Para o DNS, a ficha prática é navegar pelos registos (A, MX, NS, SOA, PTR…). A professora avisou que "faz cair em tentação" com **tipo de registo vs máquina/domínio**.

---

## 5. Perguntas que a professora já deu como exemplo

Foram dadas como "sintoma" do que sai, por isso treina-as primeiro:

| Pergunta | Resposta | Onde está no resumo |
|---|---|---|
| O UDP, como tem checksum, deteta erros e pede retransmissão? | **Falso** (só deteta e descarta) | Cap. 5, secção 3 |
| O UDP, com o seu checksum, é um protocolo seguro? | **Falso** | Cap. 5, secção 3 |
| O TCP é melhor que o UDP, por isso devíamos usar só TCP? | **Falso** (muitas aplicações tiram partido da rapidez do UDP) | Cap. 5, secção 2 |
| Uma pergunta "A uminho.pt" pede o IP do domínio `uminho.pt`? | **Não faz sentido**: `A` leva uma máquina, `uminho.pt` é um domínio | Cap. 6, secção 6 |
| A resposta de um servidor de cache é autoritativa? | **Falso** (autoritativa só vem de quem tem a base de dados da zona) | Cap. 6, secção 7 |

---

## 6. Ficha prática e prazos

- Nos apontamentos: **"2 semanas para entregar a nova ficha prática que vamos só começar na terça"**.
- Os turnos de quarta ainda não tinham começado. Para igualar, a professora decidiu dar **duas semanas inteiras** a todos ❓ (a transcrição desta parte é confusa).
- A professora disse que **vai contar** o exercício feito ❓.
- A teoria desta aula foi dada agora para **não ficar um dia antes do teste**. O teste é **à hora da aula** ❓ (data e hora exatas não estão claras na transcrição).

---

## 7. Checklist de estudo

- [ ] Cap. 5 até ao **slide 17** (portas, UDP vs TCP, checksum, segmento TCP, ACK, fluxo, aperto de mão, congestão, MSS)
- [ ] Cap. 6: **DNS** (registos, secundários/SOA, recursivo vs iterativo, autoritativa), **DHCP** (3 alocações, broadcast) e **NAT/NAPT** (tabela, checksums)
- [ ] V/F misturando **TCP e UDP**
- [ ] Armadilhas de DNS: **tipo de registo vs máquina/domínio**
- [ ] **Subnetting e supernetting** (treinar até ser automático)
- [ ] **Tabelas de routing** e **pedidos ARP** (com e sem destino na mesma rede)
- [ ] O exercício da **última aula** que ligou tudo
- [ ] **Wi-Fi**: que endereços aparecem na trama
- [ ] **Fragmentação** e **framing**
- [ ] **Todas as fichas práticas**, com a topologia do CORE
- [ ] As perguntas V/F das aulas (secção 5)

