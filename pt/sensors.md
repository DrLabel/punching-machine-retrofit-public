<!-- pt-pt: source sensors.md blob 48ee16e82a2d9e83784c894c52200f9708341563 -->
# Sensores da máquina — Tecnotransfer 15 SR <a id="machine-sensors--tecnotransfer-15-sr"></a>

Inventário dos sensores e fins de curso da máquina, a partir de duas fontes:

- **OM** — manual do operador, capítulos 11–15, páginas impressas 109–128, guardadas aqui como
  `manuals/tecnotransfer-15sr-operator-manual-p109-128-sensors.pdf`. Citado como "OM p.<página impressa>".
- **EM** — esquemas elétricos "Schemi elettrici Tecnotransfer 15SR" (Tecnology Genova, 1997), 52 páginas digitalizadas,
  guardadas no repositório da máquina `DrLabel/punching-machine` como `manuais/Punconadora-Manual-Eletrico.pdf`. Citado
  como "EM folha <n>"; a página do PDF é a folha − 2 (folha 45 = página 43 do PDF). Folhas lidas visualmente em
  2026-12-10.

Convenções:

- **Entrada** = endereço de entrada do PMC Fanuc `X<byte>.<bit>`; o número de diagnóstico (DGN/DGNS) é o mesmo (EM
  folha 51: `X00 = DGN 000`). O OM escreve "DGNS 4.3" para `X4.3`.
- **Código** = código de peça Tecnology das listas de peças do EM (`800.660.xxx` …).
- **Eixo C ON / eixo T ON** = estado lógico que o OM espera com esse eixo selecionado; uma discrepância gera os alarmes
  de "sensor avariado" do capítulo 15 do OM.
- **Bypass** = bit de diagnóstico que contorna a verificação do sensor (OM p.112–113, p.121–122; mostra o alarme 2014
  `SENSOR BYPASS ON`). Contornar pode causar danos mecânicos (OM p.112): indicado apenas para diagnóstico.
- Os modelos estão escritos como impressos; a referência real provável está entre parênteses retos quando a impressão
  tem claramente uma gralha (letra O em vez do algarismo 0, "/" em vez de "-") *(inferência)*.

## Tipo elétrico (todos os sensores de proximidade) <a id="electrical-type-all-proximity-sensors"></a>

Todos os sensores de proximidade desenhados no EM são sensores de **3 fios a 24 V DC**: +24 V, 0 V e um fio de sinal (EM
folhas 44–50). As cores dos cabos mudam de cabo para cabo e de conector para conector (o preto é 0 V no EM 44 e no
conector da matriz do EM 47): guiar-se sempre pelo número do fio. Só os fios dos próprios sensores seguem o habitual
castanho +24 V, preto saída, azul 0 V (EM 44, sensor típico). **PNP ou NPN não está indicado** em lado nenhum.
O desenho do sensor típico na folha 44 do EM (castanho +, preto saída através de uma carga, azul −) sugere que a carga
fica entre a saída e o 0 V, ou seja, PNP *(inferência)*. Medir um sensor antes de o ligar a entradas novas (a saída vai
a +24 V quando ativo = PNP).

Os fins de curso X/Y são microinterruptores mecânicos (EM folhas 42–43), não sensores de proximidade.

## Resumo <a id="summary"></a>

| # | Sensor | Marca e modelo | Código | Contacto | Entrada | Fontes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Garfo, punção, direito (FPDX) | Contrinex DW-AD-503-C8 | 800.660.130 | NA | X4.3 | OM p.109; EM 46, 51 |
| 2 | Garfo, punção, esquerdo (FPSX) | Contrinex DW-AD-503-C8 | 800.660.130 | NA | X4.6 | OM p.109; EM 46, 51 |
| 3 | Garfo, matriz, direito (FMDX) | Contrinex DW-AD-503-C8 | 800.660.130 | NA | X6.6 | OM p.109; EM 46, 51 |
| 4 | Garfo, matriz, esquerdo (FMSX) | Contrinex DW-AD-503-C8 | 800.660.130 | NA | X0.7 | OM p.109; EM 46, 51 |
| 5 | Cavilhas do punção (STP / SBTS) | Balluff BES-516-347-MOY [BES 516-347-M0Y] | 800.660.080 | NA | X2.4 | OM p.109; EM 47, 51 |
| 6 | Cilindro do punção (SCP) | Balluff BES-516-347-MOY [BES 516-347-M0Y] | 800.660.080 | não indicado | X6.3 | OM p.110; EM 47, 51 |
| 7 | Cilindro da matriz em cima (SCMS / SCM sup.) | Siemens 3RG4011/OBBOO [3RG4011-0BB00] | 800.660.060 | NA | X0.4 | OM p.110; EM 47, 51 |
| 8 | Cilindro da matriz em baixo (SCMI / SCM inf.) | Siemens 3RG4011/OBBOO [3RG4011-0BB00] | 800.660.060 | NA | X6.7 | OM p.110; EM 47, 51 |
| 9 | Cavilhas da matriz (STM / SBTI) | Balluff BES-516-324-EOC 03 [BES 516-324-E0-C-03] | 800.660.090 | não indicado | X4.4 | OM p.110; EM 47, 51 |
| 10 | Came: ponto morto superior (SPMS) | Siemens 3RG4012/3AB00 [3RG4012-3AB00] | 800.660.110 | NA | X19.5 | OM p.115; EM 45, 52 |
| 11 | Came: reposicionamento | Siemens 3RG4012/3AA00 [3RG4012-3AA00] | 800.660.110 | NF | não está no EM 51–52 | OM p.115; EM 45 |
| 12 | Came: paragem velocidade 310 | Siemens 3RG4012/3AA00 [3RG4012-3AA00] | 800.660.110 | NF | não está no EM 51–52 | OM p.115; EM 45 |
| 13 | Came: paragem velocidade 480 | Siemens 3RG4012/3AA00 [3RG4012-3AA00] | 800.660.110 | NF | não está no EM 51–52 | OM p.115; EM 45 |
| 14 | Came: interpolação | Siemens 3RG4012/3AB00 [3RG4012-3AB00] | 800.660.110 | NA | não está no EM 51–52 | OM p.115; EM 45 |
| 15 | Mesa rebatível A (`SPTS`) | Balluff BES-516-383-ES-C-S4 | — | NA | X17.5 | OM p.117; EM 49, 51 |
| 16 | Mesa rebatível B (`SPTA`) | Balluff BES-516-383-ES-C-S4 | — | NA | X21.7 | OM p.117; EM 49, 52 |
| 17 | Zero do magazine T1 (`*DECT1`, "OT1") | não indicado | — | não indicado | X0.6 | EM 46, 48, 51 |
| 18 | Zero do magazine T2 (`*DECT2`, "OT2") | não indicado | — | não indicado | X2.6 | EM 46, 48, 51 |
| 19–21 | Arrastador da mesa móvel, sensores 1–3 | não indicado; mesmo código que os n.os 5–6 *(inferência: Balluff BES 516-347-M0Y)* | 800.660.080 | não indicado | não identificada | EM 44 |
| 22 | Sensor da caixa de retalhos | não indicado (fotoelétrico? *(inferência)*) | — | não indicado | não identificada | EM 50; OM p.121, p.128 |
| 23–26 | Fins de curso X: +X, −X, "0"X, emergência X | micro | 800.280.000 | NF | ver §6 | EM 42, 51 |
| 27–31 | Fins de curso Y: +Y, −Y, "0"Y, emergência Y, pré-abrandamento Y | caixa de 5 micros | 812.090.000 | NF (pré-abrandamento NA) | ver §6 | EM 43, 51 |

31 dispositivos: 22 sensores de três fios a 24 V DC (16 com modelo no OM; o sensor de retalhos é provavelmente
fotoelétrico e o tipo dos sensores de zero T1/T2 não é mostrado) e 9 microinterruptores, mais os interruptores de
nível, pressão e térmicos da §7.

## 1. Garfos de fixação das ferramentas (OM p.109; EM folha 46) <a id="1-tool-clamping-forks-om-p109-em-sheet-46"></a>

Quatro Contrinex DW-AD-503-C8, código 800.660.130, normalmente abertos, distância de deteção de cerca de 3 mm. Dois no
magazine superior (punção), dois no magazine inferior (matriz). Detetam pinos fixos aos garfos quando os garfos
estão fechados. Cada par passa por um conector de 8 pinos na estrutura (EM 46). Punção: +24 V fio 69, 0 V fio 72,
sinais fio 71 (pino 3) e fio 70 (pino 4). Matriz: +24 V fio 33, 0 V fio 36, sinais fio 35 (pino 3) e fio 34 (pino 4).

| Garfo | Entrada | Eixo C ON | Eixo T ON | Bypass | Alarme quando avariado |
| --- | --- | --- | --- | --- | --- |
| Garfo do punção direito (FPDX, `SFP dx` 143) | X4.3 | 0 | 1 | D598.3 | 1012 |
| Garfo do punção esquerdo (FPSX, `SFP snx` 144) | X4.6 | 0 | 1 | D598.2 | 1013 |
| Garfo da matriz direito (FMDX, `SFM dx` 145) | X6.6 | 0 | 1 | D598.1 | 1010 |
| Garfo da matriz esquerdo (FMSX, `SFM snx` 146) | X0.7 | 0 | 1 | D598.0 | 1011 |

Alarmes 1010–1013 (OM p.125–126): o garfo não fechou debaixo da cabeça com o eixo T ativo, ou não abriu com o eixo C
ativo. Reset: reparar o garfo, manter FEED STOP premido cerca de 3 s e depois CYCLE START.

## 2. Cavilhas e cilindros (OM p.109–110; EM folha 47) <a id="2-dowels-and-cylinders-om-p109110-em-sheet-47"></a>

Posições dos sensores: OM p.111 (desenho da cabeça) e EM 47 (vista lateral do punção e da matriz).

| Sensor | O que verifica | Modelo / código | Entrada | Eixo C ON | Eixo T ON | Bypass | Alarme |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Cavilhas do punção (STP, `SBTS` 142, EM fio 38) | Ferramenta superior fixada na posição correta na cabeça | Balluff BES 516-347-M0Y / 800.660.080 | X2.4 | 1 | 0 | D598.5 | 1021 "BTS" |
| Cilindro do punção (SCP, `SCP` 148, EM fio 39) | Ferramenta superior fixada (como as cavilhas) | Balluff BES 516-347-M0Y / 800.660.080 | X6.3 | 0 | 1 | D598.6 | 1020 "CP" |
| Cilindro da matriz em cima (SCMS, `SCM sup.` 147, EM fio 43) | Cilindro no topo | Siemens 3RG4011-0BB00 / 800.660.060 | X0.4 | 0 | 1 | D598.4 | 1022 "CMS" |
| Cilindro da matriz em baixo (SCMI, `SCM inf.` 150, EM fio 44) | Cilindro em baixo | Siemens 3RG4011-0BB00 / 800.660.060 | X6.7 | 0 | 1 | D599.2 | 1016 "CMI" |
| Cavilhas da matriz (STM, `SBTI` 141, EM fio 42) | Ferramenta inferior fixada | Balluff BES 516-324-E0-C-03 / 800.660.090 | X4.4 | 1 | 0 | D598.7 | 1023 "BTI" |

- Os nomes dos sinais no EM confirmam que o alarme 1021 "BTS" é o sensor das cavilhas do punção e o 1023 "BTI" o das
  cavilhas da matriz (`SBTS` = X2.4, `SBTI` = X4.4 no EM 51).
- Cilindro da matriz: o texto do OM diz que o cilindro tem de estar completamente em baixo com o eixo T ON e
  completamente em cima com o eixo C ON, pelo que os dois sensores deveriam ler estados opostos. A tabela do OM
  (copiada acima) imprime os mesmos estados nas duas linhas. Verificar na máquina antes de a usar na lógica do PLC.
- Alarmes 1020–1023 e 1016 (OM p.126–127): ferramenta mal fixada ou cilindro fora de posição; reset com FEED STOP
  cerca de 3 s.

## 3. Paragem, reposicionamento, interpolação e ponto morto superior (OM p.115–116; EM folha 45) <a id="3-stop-repositioning-interpolation-and-top-dead-centre-om-p115116-em-sheet-45"></a>

Cinco sensores de proximidade num suporte do lado direito da máquina (vista de frente), virados para um tambor de cames de 5
pistas ("rocchetto a 5 piste") que roda com a prensa. Os cames são ajustados para que a cabeça pare exatamente no
ponto morto superior ou inferior (o OM p.116 mostra as posições dos cames com a cabeça no PMS/HDC).

| Pos. OM | Nome OM | Nome EM | Contacto | Modelo Siemens (OM) | Fio OM | Terminais EM (+24 / sinal / 0 V) | Entrada |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Ponto morto superior (HDC) | Sensore P.M. Sup. | NA | 3RG4012-3AB00 | 149 | 22 / 23 / 24 | X19.5 `SPMS` (149) |
| 2 | Reposicionamento | Sensore Rip. | NF | 3RG4012-3AA00 | 135 | 19 / 20 / 21 | não está no EM 51–52 |
| 3 | Paragem velocidade 310 | Sensore Velocità 310 | NF | 3RG4012-3AA00 | 134 | ver nota | não está no EM 51–52 |
| 4 | Paragem velocidade 480 | Sensore Velocità 480 | NF | 3RG4012-3AA00 | 133 | ver nota | não está no EM 51–52 |
| 5 | Interpolação | Sensore Interp. | NA | 3RG4012-3AB00 | 139 | 28 / 29 / 30 | não está no EM 51–52 |

- O EM 45 também indica os sensores de velocidade como "Sensore B.V" (terminais 46 / 47 / 48) e "Sensore A.V" (25 /
  26 / 27), NF. B.V / A.V são presumivelmente baixa / alta velocidade, ou seja, 310 / 480 *(inferência)*. O desenho
  do came no EM 45 (fila de cima: HDC, 310, interpolação; fila de baixo: 480, reposicionamento) corresponde às
  posições 1/3/5 do OM em cima e 2/4 em baixo.
- Não confundir com `SV480` (fio 5, X14.2) e `SV310` (fio 6, X14.3) no EM 51 e as lâmpadas `L480`/`L310`
  (Y84.4/Y84.5, EM 53): pelos números dos fios, estes são a seleção de velocidade, não os sensores do came
  *(inferência)*.
- A lista de peças do EM dá aos cinco o mesmo código (800.660.110) e chama-lhes a todos "NC", enquanto o desenho e o
  OM mostram 2 NA e 3 NF. Os números de modelo do OM diferem (3AB00 vs 3AA00), por isso a divisão NA/NF do OM é tida
  como correta *(inferência)*.
- HDC = X19.5 está confirmado duas vezes: o EM 52 chama a X19.5 `SPMS (149)` e o fio 149 do OM é o sensor HDC; o
  alarme 1025 "punch out of HDC range" (punção fora da zona do HDC) (OM p.127) é gerado quando X19.5 não está a 1 numa troca de ferramenta.
- Os outros quatro (fios 133–139) não estão entre as entradas PMC do EM 51–52. Vão presumivelmente para o comando da
  prensa/embraiagem e não para o PMC *(inferência)*; rastreá-los antes do retrofit.
- "310" e "480" são presumivelmente as duas velocidades da prensa em golpes por minuto; reposicionamento e
  interpolação são as partes do curso em que a chapa se pode mover *(inferência)*. No retrofit o golpe do punção
  presumivelmente continua mecânico (volante e embraiagem) *(inferência)*, comandado através do PLC do fornecedor
  (fornecedor, WhatsApp 2026-12-07); o 7.º servo só regula a profundidade do punção. Estes sensores do came são por isso
  presumivelmente ainda necessários *(inferência)*: confirmar com o fornecedor.

## 4. Mesa rebatível (OM p.117–120; EM folha 49) <a id="4-collapsible-table-om-p117120-em-sheet-49"></a>

Dois Balluff BES-516-383-ES-C-S4, normalmente abertos, leem o movimento combinado da mesa rebatível (eletroválvulas de
subida-descida e de avanço-recuo). O OM chama-lhes A e B e indica as entradas: **A = X17.5** (`SPTS` 170 no EM 51) e
**B = X21.7** (`SPTA` 169 no EM 52).

**Ainda não está esclarecido qual é cada sensor.** O EM 49 tem duas notas: "NOTA A: sensore cilindro tutto salito — quando
questo avviene il segnale va a 1" (A = cilindro todo em cima) e "NOTA B: sensore pianetto tutto avanti — il segnale è a
1" (B = mesa toda à frente). Os nomes `SPTS`/`SPTA` encaixam na mesma leitura (S = salito, A = avanti) *(inferência)*.
A tabela de estados do OM abaixo, lida à letra, sugere o contrário (B passa a 1 quando a mesa fica nivelada; A passa a
0 quando recua). Confirmar na máquina: mover a mesa e observar DGN 17.5 e 21.7.

Conectores (EM 49): "salita-discesa" +24 V fio vermelho 76 (pino 1), 0 V fio verde 78 (pino 3), sinal preto (pino 2,
sem número de fio), fio branco 77 no pino 4; "avanti-indietro" +24 V fio 73, 0 V fio 75, sinal preto (pino 2), fio
branco 74 no pino 4. Que o sensor de "cilindro em cima" esteja no conector "salita-discesa" é uma *(inferência)* a
partir dos nomes.

| Condição | A (X17.5) | B (X21.7) |
| --- | --- | --- |
| Repouso (mesa em baixo) | 1 | 0 |
| Subida M81: mesa nivelada com os tampos das mesas | 1 | 1 |
| Fim de M81: mesa recuada em direção à garganta | 0 | 1 |
| Descida M80: mesa deslocada para fora até ao batente | 1 | 1 |
| De volta ao repouso | 1 | 0 |

- **M81 (subida):** com A = 1 a válvula de SUBIDA-DESCIDA é energizada. Quando a mesa fica nivelada, B passa de 0 → 1
  e a válvula de AVANÇO-RECUO é energizada; a mesa recua e A passa a 0.
- **M80 (descida):** começa com A = 0, B = 1. B liberta a válvula de AVANÇO-RECUO; no batente A liberta a válvula de
  SUBIDA-DESCIDA; de volta ao repouso B regressa a 0.
- Segurança (EM 49): com a segurança ativa (D597.6 = 0) o relé RSP (MK2P 24 V DC, comandado por Y86.5) mantém-se
  desligado até a mesa estar em repouso, pelo que o CNC não pode ser desligado antes disso. Alarme 2015 (OM p.126):
  carregar ferramentas em JOG com a chave SJT ligada e a mesa fora de repouso. Condição de repouso memorizada: D595.2
  (OM p.121).

## 5. Outros sensores (só no EM) <a id="5-other-sensors-em-only"></a>

| Sensor | O que o EM mostra | Entrada |
| --- | --- | --- |
| Zero do magazine T1 ("OT1") | Conector "sensore 0 T1": 24 V fio vermelho 13, sinal preto 14, 0 V verde 15 (EM 48). O EM 46 marca `OT1 = X0.6` do lado da matriz. Referência do magazine de ferramentas T1. | X0.6 `*DECT1` (125) |
| Zero do magazine T2 ("OT2") | Conector "sensore 0 T2": fios 16 / 17 / 18 (EM 48); `OT2 = X2.6` do lado do punção (EM 46). | X2.6 `*DECT2` (126) |
| Arrastador da mesa móvel, sensores 1–3 | "Trascinatore piani mobili": três sensores de proximidade num conector de 4 pinos, +24 V fio 89, saída fio 90, 0 V fio 91 (EM 44). As três saídas estão ligadas em paralelo no fio 90, pelo que o controlador vê um único sinal e não consegue distinguir os sensores. Função não descrita. Código 800.660.080, o mesmo dos sensores das cavilhas e do cilindro do punção. | não identificada |
| Caixa de retalhos ("recupero sfridi") | Sensor retangular com um conector de 6 pinos: +24 V pino 1 (fio 1), sinal pino 5 (fio 2), 0 V pino 2 (fio 3) (EM 50). Caixa cheia → alarme 2033 (OM p.128); bypass D597.5. A forma sugere um sensor fotoelétrico *(inferência)*. | não identificada |

## 6. Fins de curso X e Y (EM folhas 42–43) <a id="6-x-and-y-limit-switches-em-sheets-4243"></a>

| Interruptor | Tipo | Terminais EM / fio | Entrada (EM 51, pelo nome) |
| --- | --- | --- | --- |
| +X | micro, NF (código 800.280.000) | 63 / 64 → fio 136 | não está no EM 51–52 |
| −X | micro, NF | 65 / 66 → fio 137 | não está no EM 51–52 |
| "0"X (referência) | micro, NF | 67 / 68 → fio 123 | X0.5 `*DECX` (123) |
| Emergência X | micro, NF | 61 / 62 → fio 153 | cadeia de emergência *(inferência)* |
| +Y | micro, NF (caixa de 5 micros, código 812.090.000) | 51 / 52 | não está no EM 51–52 |
| −Y | micro, NF | 53 / 54 | não está no EM 51–52 |
| "0"Y (referência) | micro, NF | 49 / 50 | X2.5 `*DECY` (124) *(inferência pelo nome; o EM 43 não dá número de fio)* |
| Emergência Y | micro, NF | 57 / 58 | cadeia de emergência *(inferência)* |
| Pré-abrandamento Y | micro, NA | 55 / 56 | não identificada |

As entradas de sobrecurso Fanuc X0.0 `*+LX`, X0.1 `*-LX`, X2.0 `*+LY` e X2.1 `*-LY` não têm número de fio no EM 51 e
estão marcadas "24CN", como `*+LT`, `*-L4` e `*RILK`: parecem ligadas a +24 V *(inferência)*. Os micros ±X/±Y
(fios 136/137 …) atuam portanto presumivelmente na cadeia de hardware/emergência; rastreá-los nas folhas M18/M20. Só o
"0"X está confirmado: fio 123 = `*DECX` (123).

A posição X e Y vem de encoders incrementais (OM p.125, alarme 2007); no retrofit os encoders dos servos
substituem-nos *(inferência)*.

## 7. Interruptores de nível, pressão e térmicos (OM capítulos 14–15; modelo não indicado) <a id="7-level-pressure-and-thermal-switches-om-chapters-1415-no-model-given"></a>

| Interruptor | Função | Diagnóstico / entrada | Alarme | Fonte |
| --- | --- | --- | --- | --- |
| Nível de óleo da eletroválvula das cavilhas | Óleo de lubrificação no mínimo | bypass D595.3 | 1037 | OM p.121, p.128 |
| Nível de óleo da eletroválvula da embraiagem | Óleo de lubrificação no mínimo | bypass D595.4 | 1036 | OM p.121, p.128 |
| Pressão de ar da eletroválvula das cavilhas | Pressão do ar | bypass D595.5 | — | OM p.121 |
| Boia do depósito de óleo de nibbling (eletrobomba) | Óleo no nível mínimo | X12.0 | 2003 (1003 na tabela do OM p.123) | OM p.123–124 |
| Térmicos dos motores (embraiagem/travão, eletrobomba) | Proteção do motor disparada | X14.7 | 2002 (1002 na tabela do OM p.123) | OM p.123–124 |
| Células de proteção de segurança (opcional) | Proteção da zona de trabalho | — | 2034 | OM p.128 |

X12.0 é `CIEP` e X14.7 é `TERM` no EM 51, coerente com o OM.

## Notas para o retrofit <a id="retrofit-notes"></a>

- **Entradas.** 31 dispositivos (§1–6), mas menos sinais PMC: os três sensores do arrastador partilham um fio, os
  micros de emergência estão na cadeia de emergência e os micros ±X/±Y e quatro sensores do came não são hoje entradas
  PMC. Estão identificadas 16 entradas PMC de sensores (§1–6: garfos 4, cavilhas e cilindros 5, HDC, mesa 2, zero T1/T2 2, "0"X e "0"Y) mais os interruptores da §7, sem contar as teclas da consola nem os alarmes dos servos.
  Isto apoia o ponto em [`axbb-e.md`](axbb-e.md) de que a maior parte das E/S da máquina passará pelo PLC do
  fornecedor (questão em aberto 4).
- **Elétrico.** Todos os sensores de proximidade são de 3 fios a 24 V DC; polaridade da saída a medir (ver acima). O PLC
  do fornecedor tem entradas NPN: os sensores PNP precisam dos módulos PC817 em [`bom.md`](bom.md) intercalados para
  converter os sinais em NPN (fornecedor, WhatsApp 2026-12-10).
- **Referenciação.** Os eixos C (estações de indexação) não têm sensor de zero; do lado da matriz o utilizador não vê
  sítio para um (WhatsApp 2026-12-07).
  As opções do fornecedor (WhatsApp 2026-12-07): referenciar cada estação uma vez e deixar o Mach3 guardar a posição
  (um encerramento correto guarda-a; perde-se após uma colisão, uma falha de energia ou um erro do operador), corrigir
  com o impulso de índice do encoder, ou montar um sensor de proximidade ou refletivo na parte que roda; os sensores de
  subida/descida do punção não dão a posição rotacional. Nota: o "0"X e o "0"Y (§6) e os sensores de zero T1/T2 (§5)
  são interruptores de referência; foi dito ao fornecedor que só o T tem um, pelo que é preciso informá-lo do "0"X/"0"Y.
- **Ainda não identificados.** Entradas dos quatro sensores do came além do HDC, dos sensores do arrastador, do
  sensor de retalhos e do fim de curso de pré-abrandamento do Y. As folhas de conectores EM 21–25 (M1, M2, M18, M19,
  M20) são o próximo sítio onde procurar.
- **Reaproveitamento.** A questão em aberto 8 em [`open-questions.md`](open-questions.md) pergunta que sensores
  existentes são reaproveitados. Esta lista é o inventário a enviar com ela, depois da adjudicação do trabalho.
