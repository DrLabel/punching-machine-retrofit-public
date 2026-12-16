<!-- pt-pt: source servo-quotes.md blob f467c9aa112e6698da0af71fb2c6a15b4468605c -->
# Orçamentos de servomotores e servodrives <a id="servo-motor-and-drive-quotes"></a>

*Atualizado em 2026-12-05.* Orçamentos pedidos à **Delta**, **Xinje** e **Leadshine** para os 7 eixos servo. A Xinje
respondeu duas vezes ([oferta 302247](#xinje-offer-302247), 380 V; [oferta 302249](#xinje-offer-302249), 220 V, motores
mais pequenos nos eixos pequenos); Delta e Leadshine ainda por responder. Nada comprado.

## Pedido enviado (2026-12-01) <a id="request-sent-2026-12-01"></a>

O mesmo requisito aos três fabricantes, com base na lista do fornecedor (ver `vendor/proposal.md`).
A cada um foi pedido que sugerisse modelos adequados e orçamentasse com prazo de entrega.

| # | Item | Especificação pedida | Qtd. |
| --- | --- | --- | --- |
| 1 | Servomotor | 3.0 kW, 2000 rpm, sem travão, veio com chaveta, carcaça de 130 mm | 2 |
| 2 | Servodrive | 3.0 kW, entrada step/direction, entrada de 400 V | 2 |
| 3 | Servomotor | 1.5 kW, 2500 rpm, sem travão, veio com chaveta, carcaça de 130 mm | 5 |
| 4 | Servodrive | 1.5 kW, entrada step/direction, entrada de 400 V | 5 |
| 5 | Cabos/conectores de potência + encoder | para os 7 conjuntos; comprimento a definir | 7 conjuntos |

O motor Leadshine de 3 kW do fornecedor tem 3000 rpm nominais (9.8 N·m); o pedido dizia 2000 rpm. Os motores FANUC
originais são de 3000 rpm nos eixos grandes e de 2000 rpm nos pequenos ([abaixo](#original-motors-fanuc-compared-with-the-proposals)).

Não indicado no pedido, a confirmar com cada resposta:
- **A tensão do motor tem de ser 400 V**, para corresponder aos servodrives de 400 V (ver a [incompatibilidade Leadshine](#leadshine-voltage-mismatch)).
- **Encoder:** incremental chega (referenciação a cada arranque, sem bateria); absoluto como alternativa.
- **Travão:** o pedido diz sem travão; a lista do fornecedor tinha travão nos motores de 3 kW. O fornecedor confirmou
  que nenhum motor precisa de travão (WhatsApp 2026-12-01); a confirmar para o eixo da profundidade do punção (questão em
  aberto 7).

## Motores originais (FANUC) comparados com as propostas <a id="original-motors-fanuc-compared-with-the-proposals"></a>

Lidos nas chapas de características da máquina (fotografias de 2026-12-02, `photos/fanuc-a6-2000-plate.png`
e `photos/fanuc-aL9-3000-plate.png`). Os 5 motores pequenos são α6/2000, os 2
grandes αL9/3000.

| Campo da chapa | Eixos pequenos (×5) | Eixos grandes (×2) |
| --- | --- | --- |
| Modelo | GE Fanuc α6/2000 | GE Fanuc αL9/3000 |
| Especificação do motor | A06B-0127-B077#7000 | A06B-0564-B075#7000 |
| Número de série / data | C97YC0078 / 97.11 | C981G0001 / 98.01 |
| Potência (contínua) | 1.0 kW | 2.0 kW |
| Velocidade | 2000 rpm | 3000 rpm |
| Binário de paragem (stall) | 6 N·m (5.6 A) | 9 N·m (17 A) |
| Tensão / corrente | 140 V, 4.6 A | 114 V, 12 A |
| Frequência | 133 Hz | 200 Hz |
| Alimentação | Inversor de 200 V, trifásico (3 phase), Y | Inversor de 200 V, trifásico (3 phase), Y |
| Isolamento / campo | F, íman permanente | F, íman permanente |

Como ler a comparação:
- A FANUC indica o **binário de paragem** (stall, contínuo, com o motor parado); os outros indicam o **binário nominal** à
  velocidade nominal. Nos catálogos de servos atuais o binário de paragem ≈ binário nominal, por isso os dois são
  comparados diretamente *(inferência)*.
- **P / ω à velocidade nominal** é calculado a partir da potência e da velocidade nominais de cada motor, para comparar o que é comparável (o binário nominal do próprio fabricante está na linha acima): α6/2000 = 1000 W / 209.4 rad/s
  = 4.8 N·m; αL9/3000 = 2000 W / 314.2 rad/s = 6.4 N·m.
- As diferenças são face ao motor FANUC do mesmo eixo. αL = série FANUC de baixa inércia.
- Os dados que não estão nas chapas (velocidade máxima, inércia do rotor, binário de pico, flange, veio, encoder) vêm
  do manual FANUC B-65142E/04 (edição GE Fanuc GFZ-65142E/04), *AC Servo Motor α series Descriptions*, fevereiro de 2001
  (`datasheets/fanuc-B-65142E-04-alpha-servo-motor-descriptions.pdf`,
  de <https://s3.amazonaws.com/Icarus/DOCUMENTS/Fanuc_Manuals_1113.pdf>, descarregado em 2026-12-02). Páginas impressas:
  folha de dados do α6/2000 p. 116, desenho de dimensões p. 132 (Fig. 3.3 (d)), código p. 106; folha de dados do
  αL9/3000 p. 189, desenho de dimensões p. 194 (Fig. 3.3 (a)), código p. 184. O binário de pico é lido na linha de
  funcionamento intermitente da curva velocidade–binário (sem número impresso), por isso é aproximado.
- Acrescentar uma coluna por cada nova proposta.

### Eixos pequenos (×5) <a id="small-axes-5"></a>

|  | FANUC α6/2000 (original) | Leadshine ELM2M-1500LB130F-H (lista do fornecedor) | Xinje MS6G-130CN20B2-41P5 (oferta 302247) | Delta ECM-B3M-K21315RS1 (candidato) | Xinje MS6G-130CN25B2-21P0 (oferta 302249) |
| --- | --- | --- | --- | --- | --- |
| Potência nominal | 1.0 kW | 1.5 kW (**+50 %**) | 1.5 kW (**+50 %**) | 1.5 kW (**+50 %**) | 1.0 kW (igual) |
| Velocidade nominal | 2000 rpm | 2500 rpm (**+25 %**) | 2000 rpm (igual) | 2000 rpm (igual) | 2500 rpm (**+25 %**) |
| Velocidade máxima | 2000 rpm (Nmax, p. 116; mais alta com o controlo FANUC HRV) | não registado | não consta dos documentos | 3000 rpm | não consta dos documentos |
| Binário contínuo | 6 N·m (de paragem) | 6 N·m (igual) | ≈ 7.2 N·m *(inferência)* (≈ **+19 %**) | 7.16 N·m (**+19 %**) | ≈ 3.8 N·m *(inferência)* (≈ **−36 %**) |
| P / ω à velocidade nominal (calculado) | 4.8 N·m | 5.7 N·m (**+20 %**) | 7.2 N·m (**+50 %**) | 7.2 N·m (**+50 %**) | 3.8 N·m (**−20 %**) |
| Binário de pico | ≈ 28 N·m até ~1500 rpm, ≈ 23 N·m a 2000 rpm (curva, p. 116) | não registado | não consta dos documentos | 21.48 N·m (≈ −23 % a baixa velocidade, ≈ −7 % a 2000 rpm) | não consta dos documentos |
| Inércia do rotor | 0.0026 kg·m² (p. 116) | não registado | não consta dos documentos | não registado | não consta dos documentos |
| Tensão do motor | classe 200 V | **220 V** (o servodrive é de 400 V, ver [incompatibilidade](#leadshine-voltage-mismatch)) | classe 380 V | 400 V | **classe 220 V** (servodrive DS5L2-21P0: 200–240 V, mono ou trifásico, 1 ou 3 fases) |
| Flange | □130 mm, encaixe Ø110 0/−0.035, 4 × Ø9 em Ø145 (p. 132) | 130 mm | 130 mm | 130 mm | □130 mm, encaixe Ø110h7, 4 × Ø9 em Ø145 (manual do DS5L2 p. 36): igual ao FANUC |
| Veio | Ø16 cónico 1:10, M10 × 1.25, chaveta 5 mm (p. 132) | não registado | com chaveta (B) | com chaveta (R) | **Ø22h6**, com chaveta (B) (p. 36) |
| Encoder | αI64 incremental (B0**77**, p. 106) | não registado | magnético de 19 bits | incremental de 24 bits (2) | magnético de 19 bits |
| Massa | 13 kg (p. 116) | não registado | não consta dos documentos | não registado | não consta dos documentos |

### Eixos grandes (×2) <a id="big-axes-2"></a>

|  | FANUC αL9/3000 (original) | Leadshine ELM2L-3000LA130ET-H (lista do fornecedor) | Xinje MS6S-130CN30B2-43P0 (oferta 302247) | Delta ECM-B3M-K21320RS1 (candidato 1) | Delta ECM-B3M-L21830RS1 (candidato 2) | Xinje MS6G-130CN25B2-22P6 (oferta 302249) |
| --- | --- | --- | --- | --- | --- | --- |
| Potência nominal | 2.0 kW | 3.0 kW (**+50 %**) | 3.0 kW (**+50 %**) | 2.0 kW (igual) | 3.0 kW (**+50 %**) | 2.6 kW (**+30 %**) |
| Velocidade nominal | 3000 rpm | 3000 rpm (igual) | 3000 rpm (igual) | 2000 rpm (**−33 %**) | 1500 rpm (**−50 %**) | 2500 rpm (**−17 %**) |
| Velocidade máxima | 3000 rpm (Nmax, p. 189; mais alta com o controlo FANUC HRV) | não registado | 6000 rpm | 3000 rpm | 3000 rpm | não consta dos documentos |
| Binário contínuo | 9 N·m (de paragem) | 9.8 N·m (**+9 %**) | 9.8 N·m (**+9 %**) | 9.55 N·m (**+6 %**) | 19.1 N·m (**+112 %**) | ≈ 9.9 N·m *(inferência)* (≈ **+10 %**) |
| P / ω à velocidade nominal (calculado) | 6.4 N·m | 9.5 N·m (**+50 %**) | 9.5 N·m (**+50 %**) | 9.55 N·m a 2000 rpm; acima de 2000 rpm menos *(inferência)* | 19.1 N·m a 1500 rpm | 9.9 N·m (**+56 %**) |
| Binário de pico | ≈ 28 N·m até 2000 rpm, ≈ 20 N·m a 3000 rpm (curva, p. 189) | não registado | 29.4 N·m (≈ +5 %) | 28.65 N·m (≈ +2 %) | 57.29 N·m (≈ +105 %) | não consta dos documentos |
| Tensão do motor | classe 200 V | 400 V | classe 380 V | 400 V | 400 V | **classe 220 V** (servodrive DS5K2-22P6, não consta dos nossos documentos) |
| Flange | □130 mm, encaixe Ø110 0/−0.035, 4 × Ø9 em Ø145 (p. 194) | 130 mm | 130 mm | 130 mm | **180 mm** | 130 mm (desenho de dimensões do modelo de 2.6 kW não consta do manual do DS5L2) |
| Veio | Ø16 cónico 1:10, M10 × 1.25, chaveta 5 mm (p. 194) | não registado | com chaveta (B) | com chaveta (R) | com chaveta (R) | com chaveta (B); diâmetro não consta dos documentos |
| Encoder | αA64 absoluto (B0**75**, p. 184) | não registado | magnético de 19 bits | incremental de 24 bits (2) | incremental de 24 bits (2) | magnético de 19 bits |
| Massa | 17 kg (p. 189) | não registado | não consta dos documentos | não registado | não registado | não consta dos documentos |
| Classe de inércia / inércia do rotor | baixa (αL), 0.00098 kg·m² (p. 189) | não registado | baixa (MS6S) | não registado | não registado | média (MS6G); valor não consta dos documentos |

### Opinião do fornecedor sobre o dimensionamento (WhatsApp 2026-12-01 e 2026-12-02) <a id="vendors-view-on-sizing-whatsapp-2026-12-01-and-2026-12-02"></a>

- Objetivo: igualar o binário nos motores de substituição. Os motores FANUC têm um binário invulgarmente alto para a sua
  potência: um motor de 1.5 kW a 3000 rpm dá cerca de 4.8 N·m contra os 6 N·m da FANUC, enquanto um motor Xinje de 1 kW
  a 1500 rpm tem um binário semelhante, pelo que nos eixos pequenos os motores de 1500 rpm são melhores do que os de
  3000 rpm. 2000 rpm também serve (portanto o motor MS6G de 2000 rpm oferecido convém-lhe), e motores de 2 kW a 2000 rpm
  serviriam para o X e o Y.
- Eixos grandes: 3 kW a 3000 rpm é melhor; motores de 2 kW a 3000 rpm também serviriam. Verificar se cabem na máquina
  carcaças de 130 mm ou de 180 mm.
- Encoders: incrementais. Nenhum motor precisa de travão (o eixo da profundidade do punção ainda por confirmar).
- Marcas: a Xinje é tão boa como a Delta (o fornecedor já usou servodrives DS5L); a Leadshine não foi usada por ele, mas
  clientes na Índia e na República Dominicana usam-na; outras marcas servem.
- As polias dentadas FANUC têm furo cónico: refurá-las para furos retos para os veios dos novos motores (2026-12-03; o
  utilizador vai fazê-lo na eletroerosão a fio). Ver a questão em aberto 15.

Conclusões:
- **A oferta 302249 (220 V)** põe motores de 1.0 kW nos eixos pequenos: a mesma potência do α6/2000, mas ≈ 3.8 N·m
  contra 6 N·m *(inferência)*, a única proposta com menos binário contínuo do que o original. O seu motor dos eixos
  grandes tem 2500 rpm nominais, abaixo das 3000 rpm do αL9. Pormenores [abaixo](#xinje-offer-302249).
- **O pedido tinha as velocidades erradas.** Os eixos grandes rodam hoje a 3000 rpm, não a 2000 rpm; os eixos
  pequenos a 2000 rpm, não a 2500 rpm. A Leadshine e a Xinje chegam às 3000 rpm nos eixos grandes; os códigos dos
  motores Delta B3 de 400 V são apenas K = 2000 rpm e L = 1500 rpm (catálogo p. 37), pelo que o candidato 1 só chega às
  3000 rpm como velocidade máxima, com menos binário *(inferência)*.
- Todas as propostas têm **binário contínuo igual ou superior** ao original nos dois eixos, exceto o Leadshine de
  1.5 kW, que é igual (6 N·m).
- Os motores de 1.5 kW têm 50 % mais potência do que os originais de 1.0 kW; um motor de 400 V de cerca de 1.0–1.3 kW
  a 2000 rpm (1.0 kW dá 4.8 N·m à velocidade nominal, como o original; 6 N·m contínuos a 2000 rpm precisam de cerca de 1.26 kW) poderia chegar para os eixos pequenos *(inferência: perguntar a cada fabricante; foi o fornecedor que os dimensionou)*.
- O **binário de pico** decide a aceleração. Eixos grandes: Xinje (29.4) e Delta K21320 (28.65) ficam mais ou menos
  iguais ao αL9 (≈ 28 N·m). Eixos pequenos: o Delta K21315 (21.48 N·m) tem menos binário de pico do que o α6/2000:
  cerca de um quarto a menos a baixa velocidade (≈ 28 N·m até ~1500 rpm), cerca de 7 % a menos a 2000 rpm (≈ 23 N·m).
  O valor do Xinje MS6G ainda falta (perguntar à Xinje).
- **Flange:** os dois motores FANUC são □130 mm com encaixe Ø110 e 4 furos Ø9 num círculo Ø145. As propostas são
  carcaças de 130 mm, mas o seu encaixe e círculo de furação não estão registados aqui: verificá-los face aos suportes
  dos motores da máquina antes de encomendar *(inferência: as carcaças de servo de 130 mm usam normalmente Ø110 /
  Ø145, mas isto tem de ser confirmado)*.
- **Veio:** os veios FANUC são de Ø16 mm **cónicos** (1:10) com porca M10; todas as propostas têm veios retos com
  chaveta. Os acoplamentos ou polias da máquina terão de mudar *(inferência)*.
- **Encoder:** os motores α6 pequenos têm encoders incrementais (αI64), os αL9 grandes absolutos (αA64).
- O α6/2000 tem um rotor pesado (0.0026 kg·m², 2.7 × o do αL9). Um substituto de menor inércia altera a relação entre
  a inércia da carga e a do rotor; a afinação do servodrive tem de ter isso em conta *(inferência)*.

## Estado <a id="status"></a>

| Fabricante | Pedido em | Resposta | Modelos propostos | Prazo de entrega |
| --- | --- | --- | --- | --- |
| Delta | 2026-12-01 | por responder | — | — |
| Xinje | 2026-12-01 | oferta 302247, 2026-12-02 ([abaixo](#xinje-offer-302247)) | servodrives DS5L2, motores MS6S-130 (3 kW) e MS6G-130 (1.5 kW), cabos de 5 m | 2 semanas |
| Xinje | não pedida; enviada pela Xinje | oferta 302249, datada de 2026-12-03 ([abaixo](#xinje-offer-302249)) | classe 220 V: servodrives DS5K2 (2.6 kW) e DS5L2 (1.0 kW), motores MS6G-130 de 2500 rpm, cabos de 5 m | 2 semanas |
| Leadshine | 2026-12-01 | por responder | — | — |

## Oferta Xinje 302247 <a id="xinje-offer-302247"></a>

Recebida em 2026-12-02 da Xinje Electronic GmbH (Andernach, Alemanha): `quotes/xinje-offer-302247.pdf`,
1 página, guardada sem alterações. Transcrita abaixo tal como escrita (descrições pela ordem impressa; o PDF escreve "Suitable DriverDS5L2…" sem
espaço).

| # | Qtd. | Descrição como escrita |
| --- | --- | --- |
| 1 | 2 | DS5L2-43P0-PTA |
| 2 | 2 | MS6S-130CN30B2-43P0; "Suitable Driver DS5L2/C2/K2-43P0-PTA/FS/FH"; DM6C-43P0-M |
| 3 | 2 | CP-SCT-B-05, CM-XL20T-05; "DS5L2/C2/K2-43P0-PTA/FS/FH MS6S-130 flange"; CNL/TH B2 |
| 4 | 5 | DS5L2-41P5-PTA |
| 5 | 5 | MS6G-130CN20B2-41P5; "Suitable Driver DS5L2/C2/K2-41P5-PTA/FH/FS" |
| 6 | 5 conjuntos | CP-SCT-B-05, CM-L15T-05; DS5L2/C2/K2-20P7-PTA/FH/FS; DS5P/L1/L2/C1/C2/K2-21P0/21P5/22P3/22P6-PTA/FH/FS; DS5C1/C2/L1/L2/P/K2-41P0/41P5/42P3/43P0-PTA/FH/FS; "for MS6L-100, MS6G-110, MS6G-130 flange"; CN/CM/TL/TH B2 E2 |

Condições como escritas: "EXW Price" (à saída da fábrica; o vendedor fica em Andernach), prazo de entrega de 2 semanas,
pagamento antecipado (T/T). Não é indicado prazo de validade.

### Verificada face ao pedido e aos manuais Xinje <a id="checked-against-the-request-and-the-xinje-manuals"></a>

Fontes:
- Manual do utilizador do DS5L2, SC5 14 20251230 v1.2.1 (`datasheets/xinje-DS5L2-user-manual.pdf`,
  de <https://cdn-en.xinje.com/2026/Updated%20manual/>, descarregado em 2026-12-02). Os números de página são os impressos.
- Catálogo MS6S-130, em chinês, impresso em setembro de 2024 (`datasheets/xinje-MS6S-130-catalog-ZH.pdf`,
  de cdn.xinje.com, descarregado em 2026-12-02). Sem números de página impressos: p. 1 = tabela de modelos, p. 2 = regra de designação.
- Manual de segurança dos motores MS6, MSC 01 20250617 (`datasheets/xinje-MS6-motor-safety-manual.pdf`,
  de <https://cdn-en.xinje.com/2026/>, descarregado em 2026-12-02): requisitos de instalação, cablagem e travão; para
  referência, nenhum valor abaixo vem dele.

Código do motor, segundo a regra de designação (manual §1.2.1 p. 5; catálogo p. 2): MS6**S** baixa inércia / MS6**G**
média inércia; 130 = flange; **CN** = encoder magnético de 19 bits, monovolta/multivolta; **30 / 20** = velocidade
nominal 3000 / 2000 rpm; **B** = veio com chaveta, retentor de óleo e furo roscado; sem **Z** = sem travão; **2** =
ficha tipo B2; **4**3P0 / **4**1P5 = classe 380 V, 3.0 / 1.5 kW. Cabos (manual §1.3.1 p. 8): **CP-…** = cabo de
encoder, **-B-** = com caixa de bateria; **CM-…** = cabo de potência sem travão (CMB = com travão), XL = 4 × 2.0 mm²,
L = 4 × 1.5 mm²; **-05** = 5 m.

| Ponto | Resultado |
| --- | --- |
| Quantidades | 2 × (servodrive de 3 kW + motor + conjunto de cabos), 5 × (servodrive de 1.5 kW + motor + conjunto de cabos): corresponde ao pedido. |
| Motor de 3 kW MS6S-130CN30B2-43P0 | Catálogo p. 1: 3.0 kW, 380 V, 130 mm, **3000 rpm nominais** (6000 máx.), 9.8 N·m nominais, 29.4 N·m de pico, encoder de 19 bits; emparelhado com DS5L2/C2/K2-43P0-PTA. O mesmo binário nominal do motor Leadshine de 3 kW do fornecedor (9.8 N·m). O pedido indicava 2000 rpm (ver a nota no início). |
| Motor de 1.5 kW MS6G-130CN20B2-41P5 | Pela regra de designação: 380 V, 1.5 kW, 130 mm, **2000 rpm nominais** (o pedido indicava 2500 rpm), média inércia. O binário nominal e o de pico não constam dos documentos descarregados: pedir à Xinje a folha de dados do MS6G-130 de 400 V (o catálogo MS6G-130 em cdn-en.xinje.com devolveu 404 em 2026-12-02). A 1.5 kW e 2000 rpm o binário nominal seria de cerca de 7.2 N·m *(inferência: P = T·ω)*, mais do que os 6 N·m do motor Leadshine do fornecedor. |
| Travão | Nenhum código de motor tem Z, e os dois cabos de potência são CM, não CMB: **sem travão** em nenhum motor, como pedido (regra de designação p. 5; cabos p. 8). A lista do fornecedor tinha travão nos motores de 3 kW; o fornecedor disse que nenhum é necessário (WhatsApp 2026-12-01); a confirmar para o eixo da profundidade do punção (questão em aberto 7). |
| Veio | B = chaveta, retentor de óleo e furo roscado: veio com chaveta, como pedido. |
| Tensão do motor | Classe 4 = 380 V para os dois motores e servodrives (p. 5). Sem a incompatibilidade 220 V / 400 V da lista Leadshine. |
| **Encoder** | CN = encoder magnético de 19 bits, monovolta/multivolta (p. 5). O cabo de encoder oferecido é o **CP-SCT-B, "com caixa de bateria"** (p. 8): é a montagem absoluta multivolta, que precisa de uma caixa de bateria de 3.6 V substituída aproximadamente a cada 2 anos (p. 10, §5.7.2). O pedido dizia que incremental chega, sem bateria. Pedir à Xinje o cabo sem caixa de bateria; sem a bateria, o servodrive pode tratar o encoder como monovolta (parâmetro P0-79 = 1, §5.7.1) e os eixos fazem a referenciação a cada arranque *(a confirmar com a Xinje e o fornecedor)*. |
| "DM6C-43P0-M" (item 2) | DM6C é uma série separada de servodrives Xinje (manual do utilizador em <https://cdn-en.xinje.com/2026/>, lido em 2026-12-02). Provavelmente indicado como outro servodrive compatível com o motor, não como peça extra *(inferência)*; não tem preço próprio. Confirmar. |
| Entrada de impulsos (DS5L2) | Impulso + direção, escolhido com os DIP switches 1 e 2: OFF (por omissão) = coletor aberto 24 V, máx. **200 kpps** ("low-speed pulse"); ON = diferencial 3.3–5 V, máx. **500 kpps** (§3.2.1 p. 45; p. 46; tabela p. 124). 5 V com a posição de 24 V não são recebidos; 24 V com a posição de 5 V queimam a resistência de entrada (p. 45). A entrada liga a 10 mA, corrente direta < 25 mA (p. 46, p. 124). Cabo de comando: par entrançado blindado, **com no máximo 3 m**, blindagem ao 0 V do controlador, controlador bem ligado à terra; acima de 100 kHz a partir de uma saída em coletor aberto é necessária uma resistência de pull-up (p. 46). |
| Compatibilidade com a AXBB-E | Saídas step/dir da AXBB-E: TTL 5 V push/pull, 20 mA, até 400 kHz, referidas à sua massa de 5 V ([`axbb-e.md`](axbb-e.md); manual da AXBB-E §9.2 figura 2, p. 23). Com os switches do DS5L2 em ON, saída → P+5V / D+5V e 5V0 da AXBB-E → P− / D− deve funcionar até 400 kHz, dentro do limite de 500 kpps *(inferência)*. Pontos a resolver: (1) a entrada do DS5L2 tem uma resistência de 150 Ω em série (p. 46), pelo que uma entrada pode consumir cerca de (5 − 1.2…1.5 V) / 150 Ω ≈ 23–25 mA, acima dos 20 mA por saída da AXBB-E; ~100 Ω a mais por sinal dá cerca de 14 mA, ainda acima dos 10 mA de ligação *(inferência: tensão direta do LED não indicada)*, ou usar um line driver. (2) Até 6 eixos na AXBB-E precisam de 12 sinais step/dir, mas só existem 8–9 saídas TTL (O9–O17); os eixos nas saídas isoladas em dreno aberto precisariam da posição de 24 V (200 kpps) e do pull-up acima de 100 kHz. O mesmo para o eixo do PLC. (3) A blindagem vai ao 5V0 da AXBB-E, que não é isolado, pelo que o 0 V da fonte de 5 V deve ser ligado à PE num único ponto *(inferência)*. |
| Peças de proteção por servodrive (1.5 kW / 3 kW) | Fusível Bussmann FWP-10B / FWP-20B (§1.5.1 p. 15); disjuntor Chint NXB-63 3P C10 / C16 (§1.5.2 p. 16); contactor LC1 D09 / "LC1 D018" como impresso, ou seja, LC1D18 (§1.5.3 p. 16); filtro EMC Schaffner FN3287-10-44-C28-R65 / FN3287-16-44-C33-R65, alternativa FT430-10 / FT430-20 (§1.5.4 p. 17). Para a secção de segurança e energia do [`bom.md`](bom.md). |
| Cabos | 5 m cada (p. 8); os comprimentos normais da Xinje são 3, 5, 8, 10, 12, 16 e 20 m (p. 8). Medir os percursos reais antes de encomendar. Todos os cabos oferecidos são do tipo normal, não a variante T de alta flexibilidade: se um percurso passar por uma corrente porta-cabos (drag chain), pedir T *(inferência)*. |
| Validade | A oferta não indica prazo de validade. Perguntar à Xinje. |

## Oferta Xinje 302249 <a id="xinje-offer-302249"></a>

Recebida em 2026-12-05 (datada de 2026-12-03) da Xinje Electronic GmbH, Andernach: `quotes/xinje-offer-302249.pdf`,
1 página, guardada sem alterações. Não diz se substitui a 302247. Transcrita abaixo tal como escrita.

| # | Qtd. | Descrição como escrita |
| --- | --- | --- |
| 1 | 2 | DS5K2-22P6-PTA |
| 2 | 2 | MS6G-130CN25B2-22P6; "Suitable Driver DS5LC2/K2-22P6-PTA/FS/FH" |
| 3 | 2 conjuntos | CP-SCT-B-05, CM-L15T-05; DS5L2/C2/K2-20P7-PTA/FH/FS; DS5P/L1/L2/C1/C2/K2-21P0/21P5/22P3/22P6-PTA/FH/FS; DS5C1/C2/L1/L2/P/K2-41P0/41P5/42P3/43P0-PTA/FH/FS; "for MS6L-100, MS6G-110, MS6G-130 flange"; CN/CM/TL/TH B2 E2 |
| 4 | 5 | DS5L2-21P0-PTA |
| 5 | 5 | MS6G-130CN25B2-21P0; "Suitable driver DS5L2/K2/C2- 21P0-PTA" |
| 6 | 5 conjuntos | CP-SCT-B-05, CM-L15T-05; *(texto de compatibilidade idêntico ao do item 3)* |

Condições como escritas: "EXW Price", prazo de entrega de 2 semanas, pagamento antecipado (T/T), sem prazo de
validade. A mesma nota de "entrega intracomunitária isenta de imposto" da 302247.

### O que mudou em relação à oferta 302247 <a id="what-changed-from-offer-302247"></a>

|  | Oferta 302247 | Oferta 302249 |
| --- | --- | --- |
| Classe de tensão | 380 V (servodrives 380–440 V, trifásicos) | **220 V** (DS5L2-21P0: 200–240 V, mono ou trifásico, p. 2, p. 4; DS5K2-22P6: não consta dos nossos documentos) |
| Eixos grandes (×2) | DS5L2-43P0 + MS6S-130CN30B2-43P0: 3.0 kW, 3000 rpm, baixa inércia | **DS5K2**-22P6 + MS6G-130CN25B2-22P6: 2.6 kW, 2500 rpm, média inércia |
| Eixos pequenos (×5) | DS5L2-41P5 + MS6G-130CN20B2-41P5: 1.5 kW, 2000 rpm | DS5L2-21P0 + MS6G-130CN25B2-21P0: **1.0 kW**, 2500 rpm |
| Cabos | 5 m; CM-XL20T (4 × 2.0 mm²) nos eixos grandes | 5 m; CM-L15T (4 × 1.5 mm²) nos 7 eixos |
| Travão | nenhum | nenhum (sem Z nos códigos dos motores, cabos CM) |
| Cabo do encoder | CP-SCT-B, com caixa de bateria | igual |
| Prazo, condições | 2 semanas, EXW, pagamento antecipado | igual |


### Verificada face aos motores FANUC e ao manual Xinje <a id="checked-against-the-fanuc-motors-and-the-xinje-manual"></a>

Fonte: manual do utilizador do DS5L2 (o mesmo ficheiro acima); páginas impressas. O catálogo MS6G-130 em
cdn-en.xinje.com continua a não devolver PDF (2026-12-05), pelo que o binário nominal e o de pico dos dois motores
não constam dos nossos documentos; os binários abaixo são P / ω *(inferência)*.

| Ponto | Resultado |
| --- | --- |
| Códigos dos motores | Regra de designação (manual §1.2.1 p. 5): MS6**G** média inércia; **CN** encoder magnético de 19 bits; **25** = 2500 rpm nominais; **B** veio com chaveta; sem Z = sem travão; **2**1P0 / **2**2P6 = **classe 220 V**, 1.0 / 2.6 kW. |
| **Eixos pequenos: binário** | 1.0 kW a 2500 rpm ≈ **3.8 N·m** nominais *(inferência)*, contra **6 N·m** de binário de paragem do FANUC α6/2000 (−36 %) e ≈ 7.2 N·m do motor de 1.5 kW da 302247. A mesma potência do original, mas a velocidade é mais alta e o binário mais baixo. Se os eixos precisarem do binário original a baixa velocidade, este motor é pequeno demais. O binário de pico (≈ 28 N·m no α6 até ~1500 rpm) não é conhecido para o MS6G: perguntar à Xinje. |
| Eixos grandes: binário e velocidade | 2.6 kW a 2500 rpm ≈ **9.9 N·m** nominais *(inferência)*, contra 9 N·m de binário de paragem do αL9/3000 (+10 %). Mas o αL9 roda a **3000 rpm** nominais; este motor tem 2500 rpm nominais, e a sua velocidade máxima não consta dos nossos documentos. Perguntar à Xinje a velocidade máxima e o binário a 3000 rpm. O MS6S-130 da 302247 fazia 3000 rpm nominais, 6000 máx., 29.4 N·m de pico. Média inércia em vez da baixa inércia do αL9. |
| **Tensão de alimentação** | Os servodrives DS5L2-2□P□ aceitam AC 200–240 V mono ou trifásico (p. 2; tabela p. 4). A máquina tem 400 V trifásico. Opções: cada servodrive em monofásico a 230 V fase-neutro (o manual diz para usar L1 e L3 em monofásico, p. 42), distribuídos pelas três fases; ou um transformador trifásico. Ressalvas *(inferência, para o eletricista e a Xinje)*: a rede a 230 V pode chegar a 253 V (+10 %), acima do máximo de 240 V do servodrive, pelo que um secundário de 400/220 V ou 400/200 V deixa mais margem do que 400/230 V; 7 servodrives monofásicos divididos 3/2/2 ficam desequilibrados e carregam o neutro; se o DS5K2-22P6 aceita monofásico não consta dos nossos documentos. Os servodrives FANUC também são da classe 200 V, pelo que a máquina pode já ter um transformador de 400/200 V que poderia ser reaproveitado *(inferência: verificar na máquina)*. Corrente de entrada em monofásico: DS5L2-21P0 6 A (3PH 4.4 A); o DS5L2-22P6 consome 8 A (3PH 7.4 A) (p. 4), DS5K2-22P6 não consta dos nossos documentos. O trabalho em 400 V é para um eletricista qualificado. |
| **Servodrive DS5K2 nos eixos grandes** | Os eixos grandes recebem um DS5**K2**, os pequenos um DS5**L2**. O DS5K2 não consta dos nossos documentos: a sua entrada de impulsos (níveis, frequência máxima), cablagem e parâmetros podem diferir dos do DS5L2 verificado face à AXBB-E em [`axbb-e.md`](axbb-e.md). Perguntar à Xinje porquê K2 e não DS5L2-22P6 (no manual do DS5L2, p. 4), e pedir o manual do DS5K2. A nota do item 2 diz "DS5LC2", provavelmente uma gralha de DS5L2/C2 *(inferência)*. |
| Flange e veio (1.0 kW) | □130, encaixe Ø110h7, 4 × Ø9 em Ø145 (p. 36): **a mesma fixação dos dois motores FANUC** (manual FANUC p. 132 / p. 194). Veio **Ø22h6** reto com chaveta, contra o cónico Ø16 1:10 da FANUC: os acoplamentos ou polias mudam *(inferência)*. Comprimento do motor 119.5 mm sem travão (p. 36). O desenho de dimensões do modelo de 2.6 kW não consta do manual do DS5L2. |
| Cabo de potência | CM-L15T, 4 × 1.5 mm², nos 7 eixos, incluindo os motores de 2.6 kW (o texto dos itens 3 e 6 indica o K2-22P6 como compatível). A saída contínua do DS5L2-22P6 é de 10.5 A (p. 4) e o manual indica fio U/V/W de 1.5 mm² para ele e para o 21P0 (p. 39) *(o valor do DS5K2 não consta dos nossos documentos)*. |
| Encoder / bateria | O mesmo cabo CP-SCT-B "com caixa de bateria" da 302247: o mesmo ponto que acima (pedir o cabo sem caixa de bateria se a referenciação a cada arranque for aceitável). |
| Proteção por servodrive de 1.0 kW | Fusível FWP-20B (p. 15); disjuntor NXB-63 3P C20 (p. 16); contactor LC1D18 (p. 16, impresso "LC1 D018"); filtro EMC Schaffner FN3287-16-44-C33-R65, alternativa FT430-20 (p. 17). São peças trifásicas (o disjuntor é 3P); a p. 17 indica filtros monofásicos FT130, pelo que o filtro e o disjuntor dependem de a alimentação ser mono ou trifásica *(inferência)*. Maiores do que para o servodrive de 1.5 kW de 380 V (FWP-10B, C10, LC1D09), porque a corrente é mais alta a 220 V. |

Email de acompanhamento da Xinje à oferta 302247 (reencaminhado na conversa de WhatsApp, 2026-12-02): os motores de
3.0 kW só existem a 1500 e 3000 rpm (oferecido o de 3000); os motores de 1.5 kW com carcaça de 130 mm só a 1500 e 2000
rpm (oferecido o de 2000); um motor de 1.5 kW a 3000 rpm só existe com carcaça de 110 mm. Entrega em 2–3 semanas (o PDF
diz 2), portes desde a Alemanha não incluídos, cerca de 3 dias úteis em trânsito; a Xinje também aceita o transitário do
próprio comprador. Uma resposta posterior da Xinje: todos os modelos de 1.5 a 3.0 kW só existem a 1500 ou 3000 rpm, pelo
que a oferta não pode ser alterada. Isto contradiz o primeiro email e a oferta 302247, que tem um MS6G-130 de 1.5 kW a
2000 rpm: perguntar à Xinje se esse motor ainda é válido.

A perguntar à Xinje (não ao fornecedor): folhas de dados dos MS6G-130CN25 de 1.0 kW e 2.6 kW (binário nominal e de
pico, velocidade máxima, inércia do rotor, desenho de dimensões e veio do de 2.6 kW); manual do DS5K2 e porquê K2; se a
302249 substitui a 302247; validade; fatura sem IVA.

## Delta: candidatos do catálogo (para verificar a resposta) <a id="delta-catalogue-candidates-for-checking-the-answer"></a>

Fonte: catálogo Delta ASDA-B3, EN, 2024-07-03 (<https://servotech.dk/wp-content/uploads/DELTA_IA-ASDA_ASDA-B3_C_EN_20240703.pdf>,
lido em 2026-12-01). Números de página impressos: tabelas dos motores de 400 V p. 48–49 (páginas 51–52 do PDF), tabela
de combinações p. 29, código do motor p. 37, código do servodrive p. 31.

Código do motor: ECM-B3M-**K** = 400 V / 2000 rpm, **L** = 400 V / 1500 rpm; encoder **2** = incremental de 24 bits,
**A** = absoluto de 24 bits; **R** = escatel + retentor de óleo, sem travão (**S** = com travão); **S** = conector
Mil-spec + diâmetro de veio normal (carcaças de 100–220 mm); **1** = produto normal. Servodrive ASD-B3-xx**43**-**L** = 400 V trifásico, impulso/direção (PT) + RS-485.
A Delta avisa que nem todas as combinações existem, pelo que cada referência tem de ser confirmada pela Delta.

| Eixo | Motor | Dados do motor | Servodrive |
| --- | --- | --- | --- |
| 1.5 kW (×5) | ECM-B3M-K21315RS1 | 130 mm, 1.5 kW, 7.16 N·m (pico 21.48), 2000 rpm (máx. 3000), 4.09 A | ASD-B3-1543-L |
| 3 kW (×2), opção 1 | ECM-B3M-K21320RS1 | 130 mm, **2 kW**, 9.55 N·m (pico 28.65), 2000 rpm (máx. 3000), 5.3 A | ASD-B3-2043-L |
| 3 kW (×2), opção 2 | ECM-B3M-L21830RS1 | **180 mm**, 3 kW, 19.1 N·m (pico 57.29), 1500 rpm (máx. 3000), 9.1 A | ASD-B3-3043-L |

Lacunas face ao pedido:
- **Não há motor de 3 kW em 130 mm** na gama B3 de 400 V. A opção 1 mantém a flange de 130 mm com aproximadamente o mesmo
  binário nominal do motor Leadshine de 3 kW (9.55 vs 9.8 N·m); a opção 2 é um verdadeiro 3 kW mas precisa de uma
  fixação de 180 mm.
- **Não há motor de 2500 rpm.** O motor de 130 mm e 1.5 kW tem 2000 rpm nominais, 3000 rpm máx.
- Alternativa ASDA-A2, mais antiga, para 3 kW, 130 mm, 3000 rpm, 400 V: ECMA-J11330 + ASD-A2-3043-M *(não verificado:
  não consta do catálogo B3, só de listagens de distribuidores; perguntar à Delta)*.

Entrada de impulsos (mesmo catálogo, especificações do servodrive de 400 V p. 33): impulso + direção até 4 Mpps em
diferencial (line driver), 200 kpps em coletor aberto. As saídas da AXBB-E são de 5 V single-ended, até 400 kHz
([`axbb-e.md`](axbb-e.md)). A página de cablagem do catálogo (p. 64) dá 2.8–3.6 V para a entrada diferencial ("Do not
input 24V power") e 24 V PULL HI para coletor aberto, pelo que 5 V single-ended não serve tal como está em nenhum dos
casos *(inferência: em coletor aberto a 200 kpps, 6,000 impulsos/volta limitam a 2,000 rpm; para 3,000 rpm usar menos
impulsos/volta, por exemplo 4,000, ou um line driver 5 V → diferencial; verificar a cablagem do CN1 no manual do
ASDA-B3)*.

Alimentação de comando: os servodrives de 400 V precisam de uma alimentação de comando monofásica separada de 380–400
VAC em L1C/L2C, não de 230 V (p. 33 e p. 64).

## Incompatibilidade de tensão Leadshine <a id="leadshine-voltage-mismatch"></a>

Encontrada nas páginas de produto da Leadshine (lidas em 2026-12-01) para a lista do fornecedor:

| Peça | Página Leadshine | Tensão |
| --- | --- | --- |
| Motor ELM2M-1500LB130F-H | <https://www.leadshine.com/product-detail/ELM2M-1500LB130F-H.html> | **220 VAC**; 6 N·m, 2500 rpm, 130 mm, sem travão |
| Servodrive EL7-RS1500PT | <https://www.leadshine.com/product-detail/EL7-RS1500PT.html> | **400 VAC trifásico (3 ph)**; 5.4 A |
| Motor ELM2L-3000LA130ET-H | <https://www.leadshine.com/product-detail/ELM2L-3000LA130ET-H.html> | 400 VAC; 9.8 N·m, 3000 rpm, 130 mm, com travão |
| Servodrive EL7-RS3000PT | <https://www.leadshine.com/product-detail/EL7-RS3000PT.html> | 400 VAC trifásico (3 ph); 11.9 A |

O motor de 1.5 kW (220 V) não corresponde ao seu servodrive (400 V). A Leadshine indica o ELM2L-1500LA100ET-H de 400 V
ao lado do EL7-RS1500PT (<https://www.leadshine.com/product-detail/servo-drive/servo/ELM2L-1500LA100ET-H%20MS10A.html>,
lido em 2026-12-01), mas esse motor tem uma flange de 100 mm e 4.9 N·m a 3000 rpm, menos do que os 6 N·m do motor de
130 mm e 220 V. Perguntado na questão em aberto 12; o fornecedor não respondeu diretamente e sugeriu antes outras marcas
(WhatsApp 2026-12-01). O utilizador notou também que a Leadshine está a descontinuar a linha EL7-RS a favor da EL7-RSS
(não verificado aqui), e que os motores Leadshine da lista estão em fim de vida *(tal como referido na conversa, não
verificado)*.

Distribuidor Delta em Portugal sugerido pelo fornecedor: Perfortronica (ligação enviada na conversa em 2026-12-01:
<https://www.perfortronica.pt/servo-drives-servo-motores/delta-servo-motor-a2-ecma>, uma página A2/ECMA, não lida aqui);
o fornecedor recomenda a série Delta **B3**.

