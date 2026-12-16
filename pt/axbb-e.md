<!-- pt-pt: source axbb-e.md blob bf37b2ba4616defa4ab8e3bf4911b41be3545d90 -->
# CNCdrive AXBB-E

Controlador de movimento Ethernet e placa de breakout numa só caixa metálica. Página do produto:
https://www.cncdrive.com/AXBB.html (lida em 2026-12-01). Loja online: https://shop.cncdrive.com/index.php?productID=965 (em
stock em 2026-12-01).
Manual: `datasheets/AXBB_E_manual.pdf`, versão 1.0003. Os números de secção abaixo
referem-se a ele.

## Factos do manual <a id="facts-from-the-manual"></a>

| Tema | Dado | Fonte |
| --- | --- | --- |
| Interface | Ethernet, cabo direto a uma placa de rede ou através de switch/router; pacotes de rede normais, sem controladores (drivers) | §1, §4 |
| IP por omissão | O manual indica tanto 10.10.10.10 (§5.1.1) como 10.10.10.11 (§5.2.1); máscara 255.255.255.0; alterado com o `UCxxx_utility.exe` | §5 |
| SO | Windows XP, 7, 8, 8.1, 10 (32/64 bits) | §4 |
| Software | UCCNC a partir da versão 1.2105, precisa de um ficheiro de chave de licença para o dispositivo; a página do produto indica também Mach3 e Mach4 | §10, página do produto |
| Eixos | **Até 6 eixos**; só 8 pinos dedicados de step/dir (4 eixos) estão acessíveis nos conectores, os restantes por remapeamento de pinos no software | §1 |
| Frequência de passos | 400 kHz no máximo | §1 |
| Saídas step/dir | Port#1 O9–O17, TTL 0/5 V não isoladas, 20 mA push/pull, referidas à massa de 5 V | §8.1.2, §9.2 |
| Saídas isoladas | Port#1 pinos 2–8, optoacopladores de 10 Mbit/s + MOSFET de canal N, até 500 mA, com tensão máxima de 24 V | §8.1.1 |
| Entradas isoladas | Port#2, 6 entradas, ânodo e cátodo acessíveis separadamente nos terminais (NPN, PNP, push-pull, interruptores), 2.2 kΩ em série, 10–30 V | §8.1.1 |
| Extensão | Port#3 IDC26, pinagem LPT normal: 12 saídas + 5 entradas, não isoladas | §8.1.3 |
| Analógico | 2 entradas 0–5 V (por exemplo, potenciómetros de override de avanço/velocidade da árvore (spindle)); 1 saída 0–5 V ou 0–10 V pelo jumper J1 | §8.2 |
| Charge pump | Saída isolada O1 (CHP), ativa só enquanto o software está a correr — para um relé de segurança | §8.3 |
| Alimentação | **Duas fontes**: 5 V DC digital (≥ 500 mA; nunca mais de 5 V) e 12–24 V para as E/S isoladas | §7 |

Incoerências no manual: dois endereços IP por omissão (acima); o J1 é "ligado = 0–10 V" na §8.2.1 mas "desligado =
0–10 V" na §9.4.2; a §1 e a §9.2 dizem 8 saídas não isoladas, e a §9.2 chama-lhes "O9 a O17", o que dá 9 pinos; a §1
também diz 8 saídas isoladas, mas a §8.1.1 indica os pinos 2–8 (7) com a charge pump em O1 (§8.3). A Port#1 tem 17
saídas no total (§8.1). Verificar na placa.

Os dois endereços IP significam muito provavelmente: 10.10.10.10 na placa de rede do PC (a §5.1.1 chama-lhe o
endereço da AXBB-E, mas é introduzido nas definições TCP/IPv4 do PC) e 10.10.10.11 na própria AXBB-E, como mostra o
`UCxxx_utility.exe` (§5.2.1) *(inferência)*. Em conformidade, o [`pc-spec.md`](pc-spec.md) usa 10.10.10.x do lado do PC.

## O que significa para esta máquina *(inferência — a confirmar com o fornecedor)* <a id="what-it-means-for-this-machine-inference--to-confirm-with-the-vendor"></a>

- **Número de eixos.** A lista do fornecedor tem 7 servos (5 × 1.5 kW + 2 × 3 kW). A máquina tem X, Y, C1, C2, T1, T2
  e a profundidade do punção (quanto o punção entra na matriz; o utilizador, 2026-12-14), ou seja, 7 eixos. O golpe do
  punção em si é mecânico: um mecanismo de volante (fornecedor) com embraiagem (fotografia do utilizador), ambos no
  WhatsApp em 2026-12-07; o fornecedor trata da puncionagem através do PLC. Que continue mecânico é uma *(inferência)* a
  partir da descrição do utilizador de 2026-12-14. A AXBB-E controla no máximo 6. **Decidido em 2026-12-01: o 7.º eixo
  é tratado pelo PLC** (ficam assim até 6 na AXBB-E): o eixo da profundidade do punção, como eixo independente, não
  sincronizado com os outros (questão em aberto 2). Se os 6
  estiverem todos na AXBB-E, só 4 têm pinos dedicados de step/dir; os outros 2 precisam de pinos remapeados no
  software (§1), e quais os pinos está ainda por confirmar.
- **Cablagem step/dir.** Os servodrives EL7-…PT recebem comandos por trem de impulsos. As saídas da AXBB-E são TTL de
  5 V single-ended, 20 mA; a §9.2 mostra-as a acionar o optoacoplador do servodrive a partir dos 5 V da placa.
  Verificar a entrada de impulsos do EL7 (diferencial / 5 V / 24 V) no seu manual; percursos longos num quadro com
  ruído podem precisar de line drivers diferenciais.
- **Número de E/S.** 6 entradas isoladas + 5 na porta de extensão é pouco para uma puncionadora (limites, fins de curso
  de referência, sensores de troca de ferramenta e de grampos, pressostatos, alarmes dos servos). A maior parte das
  E/S da máquina passará presumivelmente pelo PLC do fornecedor; a divisão entre PC e PLC é a questão em aberto 4.
- **Alimentação.** As fontes de 5 V 10 A e de 24 V 20 A do fornecedor podem alimentar as duas entradas da AXBB-E.
- **Software.** O KaraCNC tem de suportar a AXBB-E. O fornecedor quer o Mach3 (2026-12-09). O manual cobre apenas o
  UCCNC (§10); a página do produto (relida em 2026-12-09) diz que funciona com UCCNC, Mach3 e Mach4 e tem ligação para
  um instalador do plugin UCx00 para Mach3, mas não indica número de eixos nem limites de remapeamento de pinos com o
  Mach3. Questão em aberto 1.

## Compatibilidade com os servodrives Xinje DS5L2 <a id="fit-with-the-xinje-ds5l2-drives"></a>

Verificado em 2026-12-02 face à oferta Xinje 302247 ([`servo-quotes.md`](servo-quotes.md#xinje-offer-302247)). Fontes:
este manual (secções como acima) e o manual do utilizador do DS5L2
(`datasheets/xinje-DS5L2-user-manual.pdf`, páginas impressas). As conclusões
sobre a cablagem são *(inferência)* até o fornecedor as confirmar (questões em aberto 16–18).

| Sinal | DS5L2 | AXBB-E | Compatível |
| --- | --- | --- | --- |
| Impulso + direção | DIP 1–2 ON: diferencial 3.3–5 V, máx. 500 kpps; OFF (por omissão): coletor aberto 24 V, máx. 200 kpps (DIP §3.2.1 p. 45; entrada §3.2.2 p. 46; especificações dos impulsos p. 124) | O9–O17 TTL 5 V push/pull, 20 mA, 400 kHz (§8.1.2, §9.2) | Sim, com DIP 1–2 ON; o limite são os 400 kHz da AXBB-E |
| Servo on / reset de alarme | SI1 S-ON, SI2 ALM-RST: 24 V (18–28 V), NPN ou PNP (§3.2.3 p. 46–47) | Saídas isoladas, MOSFET, até 24 V / 500 mA (§8.1.1) | Sim |
| Alarme | SO2 ALM: só NPN, máx. 30 V / 50 mA (§3.2.4 p. 47–48) | Entradas isoladas 10–30 V, NPN/PNP (§8.1.1) | Sim |
| Encoder | Malha fechada no servodrive | Não é necessário (step/dir, malha aberta até ao servodrive) | Sim |

Por resolver (questões em aberto 16–18):
- **Corrente de saída:** a entrada de impulsos do DS5L2 tem uma resistência de 150 Ω em série, liga a 10 mA e aceita
  uma corrente direta inferior a 25 mA (p. 46, p. 124). A partir de 5 V consome cerca de 23–25 mA, acima dos 20 mA da
  AXBB-E; cerca de 100 Ω a mais por sinal dá cerca de 14–15 mA; ou usar um line driver *(inferência: assumida uma
  tensão direta do LED de 1.2–1.5 V, não indicada no manual)*.
- **Posição errada do DIP:** 5 V com a posição de 24 V não são recebidos; 24 V com a posição de 5 V queimam a
  resistência de entrada (p. 45).
- **Número de saídas:** 12 sinais step/dir para 6 eixos, 8–9 saídas TTL: 4 eixos em TTL; os outros 2 na extensão Port#3
  (12 saídas não isoladas, se o software permitir step/dir aí) ou nas saídas isoladas com o servodrive a 24 V
  (200 kpps; acima de 100 kHz é necessário um pull-up: 2 kΩ / 1 W do lado do servodrive ou 500 Ω / 2 W na saída do
  controlador, p. 46).
- **Número de E/S:** 7 servodrives × (S-ON + ALM) contra 6 entradas isoladas e 7 saídas isoladas (pinos 2–8; a charge
  pump é a O1): partilhar o S-ON, combinar os alarmes ou encaminhá-los pelo PLC.
- **Cabo:** cabo de comando em par entrançado blindado, no máximo 3 m, blindagem ligada ao 0 V do controlador (p. 46).
  A massa de 5 V da AXBB-E não é isolada: ligar o 0 V da fonte de 5 V à terra de proteção (PE) num único ponto.
- **Resolução:** a 400 kHz, 3000 rpm permitem no máximo 8,000 impulsos/volta e 2000 rpm 12,000; pelo caminho de 24 V
  (200 kpps) 4,000 e 6,000. Definida com a engrenagem eletrónica do servodrive. Estes valores são à velocidade nominal:
  se o motor Xinje de 3 kW for levado até ao seu máximo de 6000 rpm, 400 kHz permitem apenas 4,000 impulsos/volta.
