<!-- pt-pt: source bom.md blob fdd4943bafcfc9a8d0ea43298a94cb0209bfa3d5 -->
# Lista de materiais <a id="bill-of-materials"></a>

Lista do fornecedor: `vendor/proposal.md`.
Estado: `to quote` → `quoted` → `ordered` → `received` (a orçamentar → orçamentado → encomendado → recebido).

## As nossas alterações à lista do fornecedor <a id="our-changes-to-the-vendor-list"></a>

| Alteração | Porquê |
| --- | --- |
| Placa de porta paralela Mach3 de 5 eixos → **CNCdrive AXBB-E** | Controlador de movimento Ethernet com geração de impulsos própria (400 kHz) em vez da porta paralela do PC; E/S isoladas; funciona em Windows 10. Ver [`axbb-e.md`](axbb-e.md). |
| Dell Optiplex 780 → **PC mais recente com Windows 10** | O 780 é uma plataforma Core 2 de 2009. Ver [`pc-spec.md`](pc-spec.md). |
| **+ placa de rede de 4 portas** | Pedida pelo utilizador (ver a questão em aberto 5 para a função de cada porta). |
| **Sem cabo paralelo DB25** | Não é necessário com a AXBB-E Ethernet (o fornecedor concorda). |

## Movimento <a id="motion"></a>

| Item | Modelo | Qtd. | Estado |
| --- | --- | --- | --- |
| Servomotor AC 1.5 kW | Leadshine ELM2M-1500LB130F-H | 5 | a orçamentar |
| Servomotor AC 3 kW | Leadshine ELM2L-3000LA130ET-H | 2 | a orçamentar |
| Servodrive AC 1.5 kW | Leadshine EL7-RS1500PT | 5 | a orçamentar |
| Servodrive AC 3 kW | Leadshine EL7-RS3000PT | 2 | a orçamentar |
| Cabos de motor + encoder | — | 7 | a orçamentar (comprimento?) |
| Controlador de movimento / breakout | **CNCdrive AXBB-E** | 1 | orçamentado ([loja online da CNCdrive](https://shop.cncdrive.com/index.php?productID=965), em stock, 2026-12-01; ver [`axbb-e.md`](axbb-e.md)) |
| Licença do software de movimento | **Mach3** (ArtSoft), a escolha do fornecedor (WhatsApp 2026-12-01, de novo em 2026-12-09). Sem ficheiro de licença o Mach3 corre em modo de demonstração (limite de 500 linhas de código G); o uso comercial precisa de uma licença por máquina ([página do Mach3](https://www.machsupport.com/software/mach3/), lida em 2026-12-09). Ligação à AXBB-E presumivelmente através do plugin UCx00 da CNCdrive para Mach3 (página do produto, ver [`axbb-e.md`](axbb-e.md); a confirmar, questão em aberto 1); licença do KaraCNC: questão em aberto 1 | 1 | preço de tabela na [loja Mach3](https://www.machsupport.com/shop/mach3/) (SKU M3-M300, lido em 2026-12-09); não está incluída no suporte do fornecedor: comprada à parte (fornecedor, WhatsApp 2026-12-01) |

Servomotores, servodrives e cabos: orçamentos pedidos à Delta, Xinje e Leadshine em 2026-12-01; ver
[`servo-quotes.md`](servo-quotes.md). O orçamento no README usa agora a oferta Xinje 302247 (7 conjuntos, motores MS6S/MS6G,
servodrives DS5L2, cabos de 5 m); as linhas acima ficam como o fornecedor as indicou até ser escolhido um fornecedor. O motor Leadshine de 1.5 kW na lista do fornecedor é de 220 V enquanto o seu servodrive é de 400 V
(questão em aberto 12).

7 eixos servo, mas a AXBB-E controla no máximo 6 eixos (manual §1). **Decidido em 2026-12-01: o 7.º eixo é tratado
pelo PLC** (ficam assim até 6 na AXBB-E). Se o PLC do fornecedor tem uma saída de impulsos para esse servodrive é a
questão em aberto 2.

## PC

| Item | Modelo | Qtd. | Estado |
| --- | --- | --- | --- |
| PC de controlo, Windows 10 | ver [`pc-spec.md`](pc-spec.md) | 1 | a orçamentar |
| Placa de rede Gigabit de 4 portas | por exemplo, Intel I350-T4 (PCIe) | 1 | a orçamentar |
| Licença do Windows 10 | IoT Enterprise LTSC 2021 recomendado | 1 | a orçamentar; comprar com o PC (ver [`pc-spec.md`](pc-spec.md)) |

## Elétrico (mantido da lista do fornecedor) <a id="electrical-kept-from-the-vendor-list"></a>

| Item | Especificação | Qtd. | Estado |
| --- | --- | --- | --- |
| Módulo optoacoplador | 8 canais; escolhido: módulo PC817 de 8 canais, entrada 3.3–24 V, saída 3.3–30 V, 10 mA máx.; só para conversão de sinais (agora: sensores PNP para as entradas NPN do PLC), não para step/dir nem cargas acima de 10 mA *(inferência)* ([Amazon.es B09TK1HM63](https://www.amazon.es/dp/B09TK1HM63), vendedor DAOKAI EU, expedido pela Amazon, lido em 2026-12-01) | 2 | com preço; necessário para os sensores que sejam PNP: o PLC do fornecedor tem entradas NPN e os módulos PC817 convertem os sinais PNP em NPN (fornecedor, WhatsApp 2026-12-10); polaridade dos sensores ainda por medir; verificar a margem de entrada (nominal 3.3–24 V, a tensão de uma fonte de 24 V pode ser superior) e a corrente de entrada do PLC face ao limite de saída de 10 mA *(inferência)* |
| Bloco de relés | Omron G6B-4BND (escolhido: **G6D-F4PU DC24**, bobina de 24 V DC, em vez do G6B-4BND DC24; [Mouser](https://pt.mouser.com/ProductDetail/Omron-Automation-and-Safety/G6D-F4PU-DC24), 2026-12-02) | 3 | com preço (Mouser); o fornecedor confirmou que o G6D-F4PU DC24 serve, tal como qualquer bloco de relés com bobina de 24 V DC (WhatsApp 2026-12-02); verificar ainda a polaridade do comum face às saídas NPN (sinking) do PLC, e a capacidade dos contactos |
| Fonte de alimentação 5 V DC | 10 A | 1 | a orçamentar (alimenta também a lógica da AXBB-E, só 5 V) |
| Fonte de alimentação 24 V DC | 20 A | 1 | a orçamentar (alimenta também as E/S isoladas da AXBB-E, 12–24 V) |
| Relé de estado sólido | especificação não indicada (fotografia: Omron G3NA-210B); escolhido: **G3NA-210B-UTU AC100-240** (entrada 100–240 V AC, [Mouser](https://pt.mouser.com/ProductDetail/Omron-Automation-and-Safety/G3NA-210B-UTU-AC100-240), 2026-12-01) | 2 | com preço (Mouser, em stock); a entrada é AC 100–240 V, confirmar com o fornecedor como é comandado |

## Segurança e distribuição de energia (não estão na lista do fornecedor) <a id="safety-and-power-distribution-not-in-the-vendor-list"></a>

A lista do fornecedor não tem peças de segurança nem de proteção. Estas linhas são lugares reservados para que a lista
de materiais não seja lida como completa; o que é necessário vem dos esquemas elétricos do fornecedor e da questão em
aberto 9. O trabalho na rede elétrica e em 400 V é para um eletricista qualificado.

| Item | Especificação | Qtd. | Estado |
| --- | --- | --- | --- |
| Relé de segurança / controlador de segurança | Cadeia de paragem de emergência, paragem do eixo do punção. A saída charge pump O1 da AXBB-E pode acionar um relé que corta a energia quando o software para (manual §8.3); isso é um watchdog, não uma função de segurança, pelo que a cadeia de paragem de emergência tem de ser cablada | 1 | a definir (questão em aberto 9) |
| Botões de paragem de emergência | — | TBD | a definir (questão em aberto 9); verificar quais dos existentes são reaproveitados |
| Contactor principal da potência dos servodrives | — | TBD | a definir |
| Disjuntores / fusíveis para os 7 servodrives e as fontes de comando | 5 × 5.4 A + 2 × 11.9 A conforme as páginas Leadshine (ver [`servo-quotes.md`](servo-quotes.md#leadshine-voltage-mismatch)); emparelhamento do servodrive de 1.5 kW ainda em aberto (questão 12); corrente de entrada a partir dos manuais dos servodrives | TBD | a definir; verificar também a alimentação existente da máquina |
| Filtros de rede / reatâncias de linha | conforme o manual do servodrive | TBD | a definir |
| Resistências de travagem | conforme o manual do servodrive e a carga do eixo | TBD | a definir |
| Proteções: cortina de luz ou proteções fixas no punção, encravamentos de proteções/portas | — | TBD | a definir (questão em aberto 9) |
| Cablagem STO / enable dos servodrives para o relé de segurança | conforme o manual do servodrive | 7 | a definir (questão em aberto 9) |
| Alimentação e comando do travão de retenção | para qualquer motor com travão (o motor de 3 kW do fornecedor tem um, [`servo-quotes.md`](servo-quotes.md#leadshine-voltage-mismatch)) | TBD | não necessário segundo o fornecedor (WhatsApp 2026-12-01); confirmar para o eixo da profundidade do punção, identificado como tal só em 2026-12-14 |
| Fins de curso de sobrecurso cablados | reaproveitar os existentes? | TBD | a definir (questão em aberto 8) |
| Line drivers step/dir (5 V single-ended → diferencial) | só se os servodrives precisarem de entradas diferenciais (questão em aberto 3) | TBD | a definir |

## Removidos <a id="removed"></a>

| Item |
| --- |
| Placa de interface Mach3 de 5 eixos (vallder.com) |
| Cabo DB25 macho-fêmea, 3 m |
| Dell Optiplex 780 |

