<!-- pt-pt: source open-questions.md blob 7a9c1ebafe9bc052f7622e4333a0b4b3186c6829 -->
# Questões em aberto para o fornecedor <a id="open-questions-for-the-vendor"></a>

A responder antes de comprar seja o que for. Registar cada resposta com a data e quem respondeu.

**Decidido em 2026-12-02:** as questões são reunidas aqui e só enviadas ao fornecedor depois da adjudicação do trabalho.

1. **Software na AXBB-E.** O KaraCNC funciona com a CNCdrive AXBB-E em vez da placa de porta paralela? Sobre que
   software de base (UCCNC, Mach3 + plugin UC, Mach4)? Que licenças são necessárias (UCCNC, Mach, KaraCNC) e estão
   incluídas no preço do suporte?
   - *Declaração do fornecedor (2026-12-09, transmitida pelo utilizador):* o fornecedor quer instalar o **Mach3**.
   - *Resposta (WhatsApp 2026-12-01):* o software é o Mach3, e a licença do Mach3 é comprada à parte (não está incluída
     no preço do suporte). O fornecedor escreveu também que a placa de interface será substituída pela CNCdrive AXBB
     (ligação enviada) e que o cabo paralelo de 25 pinos não é necessário.
   - A nossa opinião: se o KaraCNC assentar no Mach3, manter o Mach3. O Mach4 não é uma atualização direta: é um
     programa novo, com ecrãs próprios, scripts em Lua em vez das macros VB do Mach3, perfis próprios e uma interface
     de plugins própria, pelo que um KaraCNC baseado no Mach3 (ecrãs, macros de troca de ferramenta e do punção) teria
     de ser reescrito *(inferência, não verificada na documentação da ArtSoft)*. O driver de porta paralela do
     Mach3 não funciona em nenhum Windows de 64 bits; o Windows 10 é indicado para dispositivos de movimento externos
     (página do Mach3, https://www.machsupport.com/software/mach3/, lida em 2026-12-09). Esse limite não se aplica
     aqui porque o movimento passa pela AXBB-E por Ethernet *(inferência)*. O Mach3 controla no máximo 6 eixos (mesma
     página): chega para 6 eixos na AXBB-E mais o 7.º no PLC, sem margem.
   - Ainda em aberto: o KaraCNC assenta no Mach3 (screenset, macros, plugins)? Existe uma versão do KaraCNC para
     Mach4, e o fornecedor dar-lhe-ia suporte pelo mesmo preço? Que versão do Mach3 e que plugin UCx00 da CNCdrive para
     a AXBB-E? O Mach3 com esse plugin controla os 6 eixos, com step/dir dos eixos 5–6 em pinos remapeados (Port#3 ou
     as saídas isoladas, ver a questão 16)? A licença do Mach3 e a licença do KaraCNC estão incluídas no preço do
     suporte?
   - Passagem posterior para o Mach4 (só depois de a máquina funcionar com o Mach3): que partes do KaraCNC são plugins
     compilados (DLL) e quais são ecrãs, macros e Brains que conseguimos ler? Recebemos o código-fonte das macros, dos
     ecrãs e de eventuais plugins? A licença do KaraCNC permite-nos modificá-lo ou passá-lo nós mesmos para o Mach4, e
     isso acabaria com o suporte do fornecedor?
2. **Número de eixos.** A lista tem 7 servos; a AXBB-E controla no máximo 6 eixos (manual §1).
   - *Resposta (2026-12-01):* o 7.º eixo é tratado pelo PLC.
   - *Resposta (WhatsApp 2026-12-01 e 2026-12-07):* é um eixo independente, não sincronizado com os outros; o seu
     regresso a zero antes de uma troca de ferramenta pode ser programado no PLC e acedido através do Mach3. A
     puncionagem em si é feita pelo PLC e o movimento dos eixos pelo Mach3.
   - O 7.º servo regula a **profundidade do punção** (quanto o punção entra na matriz; o utilizador, 2026-12-14). O golpe
     do punção é um mecanismo de volante com embraiagem (WhatsApp 2026-12-07) e presumivelmente continua mecânico
     *(inferência)*.
   - Ainda em aberto: que eixo da máquina vai para cada motor (X, Y, C1, C2, T1, T2, punção), e qual fica no PLC? Que
     modelo de PLC, e tem uma saída de impulsos de alta velocidade (frequência?) para esse servodrive? Como é que o
     KaraCNC comanda esse eixo através do PLC, e como é feita a sua referenciação? O eixo da profundidade do punção é o
     que hoje está no Fanuc Power Mate, e qual dos motores existentes o aciona?
3. **Interface dos servodrives.** Como são os servodrives EL7-RS…PT ligados à AXBB-E: step/dir de 5 V single-ended,
   ou line drivers diferenciais? Sinais de servo enable, alarme e reset de alarme — para a AXBB-E ou para o PLC?
4. **Divisão das E/S entre PC e PLC.** Que sinais vão para a AXBB-E (6 entradas isoladas, 7 saídas isoladas mais a
   saída charge pump, extensão IDC26) e quais para o PLC? Os 2 módulos optoacopladores ainda são necessários com a
   AXBB-E? Como comunicam o PC e o PLC (série, Modbus, Ethernet, linhas de E/S)?
   - *Resposta (WhatsApp 2026-12-01):* Modbus TCP ou Modbus RS485 (o fornecedor tem os dois PLC; um conversor USB para
     RS485 serve para o PLC). As E/S em falta são acrescentadas através do PLC, que está incluído no preço.
   - *Resposta (WhatsApp 2026-12-10):* o PLC tem entradas NPN; os sensores PNP precisam dos módulos PC817 intercalados.
5. **Placa de rede de 4 portas.** Para que serve cada porta?
   - *Resposta (WhatsApp 2026-11-30 e 2026-12-01):* funciona com USB, e há também uma placa Ethernet; a placa de controlo
     de movimento precisa de uma porta de rede própria; RJ45 para tudo seria bom.
   - Cabos: 3 a 5 m é o comprimento normal (fornecedor, 2026-12-01).
6. **PC.** Requisitos mínimos para o KaraCNC; funciona em Windows 10 IoT Enterprise LTSC 2021? Ecrã tátil ou monitor +
   teclado? Ferramenta de acesso remoto para o suporte online?
   - *Resposta (WhatsApp 2026-12-01):* qualquer PC atual com Windows 10. O Windows 11 só foi testado em bancada, não numa
     máquina: manter o Windows 10.
7. **Motores e mecânica.** Os motores de flange de 130 mm encaixam nos suportes e acoplamentos existentes, ou são
   necessárias placas adaptadoras (quem as projeta)? Que eixos precisam de travão? Encoders absolutos ou incrementais,
   e como é feita a referenciação?
   - *Respostas (WhatsApp 2026-12-01, 2026-12-07, 2026-12-10):* nenhum eixo precisa de travão; encoders incrementais. O
     utilizador monta os novos motores; o fornecedor pode enviar desenhos mecânicos para adaptadores e fixações se for
     preciso. Referenciação: sensores no X e no Y são fáceis; os eixos de indexação automática (C) precisam de sensores
     extra e respetivos batentes (sensor dogs), ou cada estação é referenciada uma vez e o Mach3 guarda a referência até uma
     colisão, falha de energia ou erro do operador, corrigida com o impulso de índice do encoder (ver [`sensors.md`](sensors.md#retrofit-notes)).
     Ainda em aberto: onde pode ficar um sensor de zero do C do lado da matriz (o utilizador não vê sítio para um,
     2026-12-07). A resposta sobre os travões é anterior à identificação do 7.º eixo como profundidade do punção:
     confirmá-la para esse eixo.
8. **Equipamento existente.** O que acontece ao Fanuc 0-P, ao Power Mate e aos servoamplificadores e motores
   existentes? Que sensores, fins de curso, hidráulica/pneumática e mecânica da torre de ferramentas existentes são
   reaproveitados?
9. **Segurança.** Cadeia de paragem de emergência, relés de segurança, proteções e cortinas de luz; como é usada a
   charge pump da AXBB-E; conformidade CE da máquina final.
10. **Entregáveis e condições.** Formato dos esquemas elétricos; código-fonte do programa do PLC; cópias de segurança
    dos parâmetros; calendário de pagamentos; o que está coberto se o retrofit não funcionar; período de suporte após
    a entrada em serviço.
    - *Forma de trabalhar do fornecedor (WhatsApp 2026-12-10):* (1) ele lista o hardware elétrico/eletrónico a comprar;
      nós listamos os sensores, interruptores e válvulas pneumáticas/hidráulicas com as suas especificações; ele desenha
      a cablagem para o PLC e para a interface de movimento; (2) nós montamos os novos servomotores; (3) nós cablamos a
      máquina, e a cablagem é testada online à medida que avança; (4) instalação e configuração do software, todas as
      entradas e saídas testadas, macros e brains programados; (5) teste online e afinação, formação do operador; o
      software CAM no PC de desenho também pode ser instalado online.
    - *Esforço (WhatsApp 2026-11-30):* mecânica 20–30 h, elétrica 50–70 h, depois 10–15 h de programação e configuração
      online; a última fase online estende-se por 2–3 semanas. No local, a equipa do fornecedor faz isto normalmente em
      2–3 semanas.
    - *Disponibilidade:* o fornecedor fica livre dos projetos atuais a partir de **fevereiro** (WhatsApp 2026-12-10).
11. **Orçamentos.** *(Pormenores fora da cópia pública.)*
12. **Tensão do motor de 1.5 kW.** A lista do fornecedor emparelha o motor Leadshine ELM2M-1500LB130F-H (220 VAC) com o
    servodrive EL7-RS1500PT (400 VAC trifásico, 3 ph). Qual é a intenção: motores de 220 V com servodrives
    EL7-RS1500P (e como são alimentados a partir da rede de 400 V), ou motores de 400 V (que modelo, e uma flange de
    100 mm encaixa)? Ver [`servo-quotes.md`](servo-quotes.md#leadshine-voltage-mismatch).
13. **Frequência de passos e resolução por eixo.** A AXBB-E fornece no máximo 400 kHz (manual §1). Às velocidades
    nominais dos motores do fornecedor (2,500 rpm para 1.5 kW, 3,000 rpm para 3 kW, [`servo-quotes.md`](servo-quotes.md#leadshine-voltage-mismatch))
    isso dá no máximo 9,600 e 8,000 impulsos por volta do motor *(inferência)*. O limite da própria entrada de impulsos
    do servodrive para o tipo de entrada usado pode ser menor (por exemplo, Delta ASDA-B3: 200 kpps em coletor aberto,
    ou seja, 4,800 e 4,000 impulsos/volta). Para cada eixo: passo do fuso de esferas ou relação de transmissão, a
    velocidade máxima necessária, a engrenagem eletrónica que o fornecedor vai definir no servodrive e a resolução
    resultante em mm (ou graus) por impulso. A mesma questão para o eixo do PLC.
14. **Passagem de controlo entre a AXBB-E e o PLC (eixo do PLC)** (segue a questão 2). O PLC comanda o golpe do punção
    (embraiagem) e o eixo da profundidade do punção, a AXBB-E comanda X, Y, C e T, pelo que a sequência "posicionar,
    acertar a profundidade, depois puncionar" fica dividida entre os dois controladores, o que afeta os tempos e a
    segurança *(inferência)*. Como é feita a passagem, e o que para o punção se o PC ou a AXBB-E falharem? O fornecedor
    diz que é o Mach3 que limita a velocidade, e que são possíveis velocidades próximas das atuais se a altura do punção
    for bem controlada (WhatsApp 2026-12-07). O máximo atual é 480, ou 310 em nibbling (utilizador, no mesmo dia; golpes
    por minuto *(inferência)*).
15. **Dimensionamento dos motores face aos motores FANUC originais.** A máquina tem 5 × α6/2000 (1.0 kW, 6 N·m de binário
    de paragem (stall), 2000 rpm) e 2 × αL9/3000 (2.0 kW, 9 N·m de binário de paragem, 3000 rpm), ver [`servo-quotes.md`](servo-quotes.md#original-motors-fanuc-compared-with-the-proposals).
    O pedido indicava 1.5 kW / 2500 rpm e 3 kW / 2000 rpm. Que eixo é qual, que velocidade e binário de pico precisa
    realmente cada um, e 1.0 kW chega para os eixos pequenos? Os dados FANUC (binário de pico, inércia, flange, veio
    cónico Ø16) estão agora na comparação, a partir do manual FANUC B-65142E/04. O encaixe e o diâmetro de furação dos
    novos motores coincidem com os suportes existentes, e que acoplamentos ou polias substituem os veios cónicos?
    - *Resposta (WhatsApp 2026-12-02 e 2026-12-03):* para igualar o binário, o fornecedor prefere nos eixos pequenos
      motores de 1500 ou 2000 rpm a motores de 3000 rpm, e nos grandes 3 kW (ou 2 kW) a 3000 rpm. As polias dentadas
      existentes são mantidas e refuradas do furo cónico FANUC para os novos veios retos (utilizador, na eletroerosão a
      fio). Ver [`servo-quotes.md`](servo-quotes.md#vendors-view-on-sizing-whatsapp-2026-12-01-and-2026-12-02).
16. **Saídas step/dir para 6 eixos na AXBB-E** (servodrives Xinje DS5L2, ver [`axbb-e.md`](axbb-e.md#fit-with-the-xinje-ds5l2-drives)).
    6 eixos precisam de 12 sinais step/dir; a AXBB-E tem 8–9 saídas TTL (O9–O17), o suficiente para 4 eixos. Os outros
    2 vão para as saídas da extensão Port#3 (o software de movimento, Mach3 com o plugin UC e KaraCNC, permite step/dir aí? Ver a questão 1) ou para as saídas isoladas com os
    servodrives configurados para entrada de 24 V (200 kpps; acima de 100 kHz um pull-up de 2 kΩ / 1 W no servodrive, manual do DS5L2 p. 46)? Que eixos vão para onde?
17. **Sinais de servo-on, reset de alarme e alarme para 7 servodrives.** Cada DS5L2 tem S-ON (SI1), ALM-RST (SI2) e
    ALM (SO2). A AXBB-E tem 6 entradas isoladas e 7 saídas isoladas (pinos 2–8; a charge pump é a O1). Uma saída S-ON é
    partilhada por todos os servodrives e os alarmes combinados numa entrada, ou estes sinais passam pelo PLC?
18. **Cablagem da entrada de impulsos do DS5L2.** Com os DIP switches 1–2 em ON (entrada 3.3–5 V) cada entrada consome
    cerca de 23–25 mA através da sua resistência de 150 Ω, acima dos 20 mA por saída da AXBB-E. Resistência em série
    (cerca de 100 Ω) ou um line driver? Os cabos de comando estão limitados a 3 m (par entrançado blindado): onde ficam
    os servodrives em relação à AXBB-E? Onde é ligado à PE o 0 V da fonte de 5 V?
19. **Servodrives de 220 V (oferta Xinje 302249).** A segunda oferta Xinje usa servodrives da classe 220 V
    (DS5L2-21P0: 200–240 V, mono ou trifásico; DS5K2-22P6: não está nos nossos documentos), ver [`servo-quotes.md`](servo-quotes.md#xinje-offer-302249). O transformador FANUC 400/200 V
    da máquina existe e pode alimentar 7 servodrives, ou cada servodrive deve funcionar em monofásico a 230 V
    fase-neutro, ou é preferível a oferta de 380 V (302247)? A rede a 230 V pode chegar a 253 V, acima do máximo de 240 V
    dos servodrives, e 7 servodrives monofásicos carregam as fases de forma desigual *(inferência)*. Com motores de
    1.0 kW / 2500 rpm (≈ 3.8 N·m, contra 6 N·m no α6/2000) nos eixos pequenos e de 2.6 kW / 2500 rpm nos grandes (o
    αL9 roda a 3000 rpm), o binário e a velocidade chegam (ver a questão 15)?
20. **Questões feitas no WhatsApp em 2026-11-30, ainda sem resposta:** a folga (backlash) dos eixos C (folga na rotação
    da ferramenta) é configurável? Podem manter-se os botões físicos existentes (cycle start, stop, velocidade
    25/50/75/100 %, jog X+/X−/Y+/Y−, desbloqueio/troca/carga de ferramenta)? Qual é o preço à hora da assistência a
    avarias depois de o trabalho estar concluído? A máquina vai manter pelo menos todas as funções que tem hoje?
21. **Programas CNC existentes.** O fornecedor usa o CNCKAD com o pós-processador Amada Aries e tem no Mach3 um
    conversor de ficheiros a partir de códigos Amada (WhatsApp 2026-12-01). Manter os ficheiros de programa atuais da
    máquina exige um conversor escrito para eles, cobrado à parte, e os manuais do utilizador e do programador da
    máquina (os ciclos fixos são a parte complicada: nibbling, puncionagem em grelha (padrões de furos), puncionar numa linha, uma janela,
    um círculo com nibbling). Programas de exemplo enviados em 2026-12-01. Mantemos os programas antigos, ou passamos
    para o CAM do fornecedor? Que licença de CAM, e a que custo?
22. **Sensor de chapa presa (strip-miss).** A máquina não tem nenhum sensor que a pare quando a chapa fica presa ao
    punção; o fornecedor pode programá-lo se montarmos um (WhatsApp 2026-12-07). Que sensor, e onde?
23. **Reposicionamento da chapa** continua possível: programação normal com os controladores do fornecedor (WhatsApp
    2026-12-10).
