<!-- pt-pt: source CHANGELOG.md blob 0081ef7726b815e790b93b765a522db3be5a1714 -->
# Registo de alterações <a id="changelog"></a>

## 2026-12-14

- Registadas as respostas do fornecedor na conversa de WhatsApp (2026-11-30 a 2026-12-10). `open-questions.md`:
  respostas às questões 1 (Mach3, licença comprada à parte), 2 (eixo independente no PLC), 4 (Modbus TCP/RS485,
  entradas do PLC NPN), 5, 6 (Windows 10), 7 (sem travões, encoders incrementais, opções de referenciação), 10 (forma
  de trabalhar do fornecedor, esforço, disponível a partir de fevereiro), 15 (1500 ou 2000 rpm em vez de 3000 rpm nos
  eixos pequenos, polias refuradas); 14 reformulada; novas 20–23 (questões de 2026-11-30 sem resposta, programas CNC
  existentes e CAM, sensor de chapa presa, reposicionamento da chapa). `servo-quotes.md`: opinião do fornecedor sobre o
  dimensionamento, email de acompanhamento da Xinje, travões, notas sobre Leadshine e Delta. `bom.md`: PC817 necessários
  para sensores PNP, relé confirmado, licença Mach3 não incluída, sem alimentação de travões. `sensors.md`: o PLC é NPN,
  opções de referenciação.
- **7.º eixo corrigido:** regula a profundidade do punção (quanto o punção entra na matriz), não o golpe do punção, que
  continua mecânico (volante e embraiagem) e é comandado pelo PLC (`axbb-e.md`, `sensors.md`, `open-questions.md`,
  README).

- Versão em português europeu (PT-PT) em `pt/`, espelhando todos os ficheiros Markdown exceto `AGENTS.md`,
  atualizada a pedido por um agente de IA (sem API paga, nada automático), através de um PR em `docs/pt-pt-sync`.
  `tools/translate_pt.py` prepara o trabalho e recusa traduções que alterem números, código, ligações, marcadores de
  privado (private), títulos, tabelas ou colunas de valores. A cópia pública inclui `pt/`;
  `pt/<path>` fica de fora sempre que `<path>` fica, e os cabeçalhos de valores em português são reconhecidos
  (`tools/make_public.py`). O README tem ligação para a versão PT-PT; adicionada a secção §6 do `AGENTS.md`.

## 2026-12-12

- `README.md`: estado atualizado (data, segunda oferta Xinje 302249, inventário de sensores de 2026-12-10 com os
  sensores ainda por identificar, incluindo o fim de curso de pré-abrandamento do Y); a tabela de ficheiros indica as
  duas ofertas Xinje; linha da licença do Mach3 no orçamento privado reescrita (a inferência é a moeda, não o valor).
- Cópia pública: o aviso passa a incluir `manuals/` entre as pastas deixadas de fora (`tools/make_public.py`).

## 2026-12-10

- `sensors.md`: inventário dos sensores e fins de curso da máquina (31 dispositivos) com modelo, código de peça
  Tecnology, contacto, entrada PMC, o que cada um verifica e os alarmes e bits de bypass relacionados. Fontes:
  capítulos 11–15 do manual do operador (adicionados como
  `manuals/tecnotransfer-15sr-operator-manual-p109-128-sensors.pdf`) e os esquemas elétricos em
  `DrLabel/punching-machine` (folhas 42–52). Todos os sensores de proximidade são de 3 fios a 24 V DC; PNP/NPN ainda
  por medir. Sensores do came além do HDC, o arrastador da mesa móvel e os sensores de retalhos ainda não
  associados a uma entrada.

## 2026-12-09

- `bom.md` e `README.md` passaram de UCCNC para Mach3: linha da licença do Mach3 (preço de tabela da loja Mach3, lido
  em 2026-12-09; privado), UCCNC mantido só como alternativa. A lista de estado regista a decisão pelo Mach3.
- O fornecedor quer instalar o Mach3. Questão em aberto 1 atualizada: manter o Mach3 se o KaraCNC assentar nele, já
  que o Mach4 não é uma conversão direta *(inferência)*; perguntar se existe KaraCNC para Mach4, que plugin da AXBB-E
  é usado e que licenças estão incluídas. Fontes: página do Mach3 (porta paralela incompatível com Windows de 64 bits, limite de 6 eixos) e
  página do produto AXBB-E, ambas lidas em 2026-12-09. Nota em `axbb-e.md`; a questão 16 passa a referir o Mach3.
  Questões sobre uma futura passagem para Mach4 (plugins compilados, código-fonte, condições de licença).

## 2026-12-05

- Segunda oferta de servos da Xinje, 302249 (datada de 2026-12-03): PDF em `quotes/` (privado), transcrição e
  comparação com a 302247 e com os motores FANUC em `servo-quotes.md`. Servodrives da classe 220 V (DS5K2 nos eixos
  grandes, DS5L2 nos pequenos), motores MS6G-130 a 2500 rpm: 2.6 kW nos eixos grandes, 1.0 kW nos pequenos
  (≈ 3.8 N·m contra 6 N·m no α6/2000 original, *inferência*). Nota no orçamento corrente (privado). Questão em
  aberto 19.

## 2026-12-02

- AXBB-E verificada face aos servodrives Xinje DS5L2 (`axbb-e.md`); questões em aberto 16–18. As perguntas ao
  fornecedor são reunidas e só enviadas depois da adjudicação do trabalho.
- Opção de suporte escolhida: suporte online, do início ao fim (oferta do fornecedor). Adicionada ao orçamento
  corrente (privado).
- Manual FANUC B-65142E/04 adicionado a `datasheets/`: velocidade máxima, inércia do rotor, binário de pico (a
  partir das curvas), flange (□130, encaixe Ø110, 4 × Ø9 em Ø145), veios cónicos Ø16 e encoders dos α6/2000 e
  αL9/3000 originais adicionados à comparação. O motor pequeno da Delta tem menos binário de pico do que o α6 (cerca
  de −23 % a baixa velocidade, −7 % a 2000 rpm).
- Orçamento corrente: oferta de servos Xinje 302247 adicionada (privado).
- Motores FANUC originais lidos nas chapas de características (5 × α6/2000, 2 × αL9/3000) e comparados com os
  motores Leadshine, Xinje e Delta (potência, velocidade, binário) em `servo-quotes.md`; fotografias das chapas em
  `photos/` (não públicas). O pedido tinha as velocidades trocadas em relação aos originais. Adicionada a questão em
  aberto 15.
- Recebida a oferta de servos Xinje 302247: PDF em `quotes/` (privado), transcrição e verificação face ao pedido em
  `servo-quotes.md`. Manual do servodrive Xinje DS5L2, catálogo MS6S-130 e manual de segurança dos motores MS6
  adicionados a `datasheets/`.
- Blocos de relés mudados de Omron G6B-4BND DC24 (sem stock) para G6D-F4PU DC24 (3); orçamento corrente atualizado
  (privado). Polaridade da entrada e capacidade dos contactos ainda por confirmar.

## 2026-12-01

- Correções da revisão: lugares reservados para segurança e distribuição de energia na lista de materiais; questões
  em aberto 13 (frequência de passos e resolução por eixo) e 14 (que eixo vai para o PLC); número de saídas da AXBB-E
  e endereços IP esclarecidos; nota sobre a compra da licença Windows IoT. Cópia pública: o AGENTS.md deixa de ser
  publicado, removidos o título "Public copy" vazio e a regra dos PR, o aviso diz que os documentos do fornecedor não
  estão incluídos, a geração falha com ligações para ficheiros excluídos, mais moedas e tabelas não analisadas.
- Preço da AXBB-E na loja online da CNCdrive e 2 × módulos optoacopladores PC817 de 8 canais da Amazon.es
  adicionados à lista de materiais (preços privados). Escolhidos os blocos de relés G6B-4BND DC24 (3) e o SSR
  G3NA-210B-UTU AC100-240 (2); orçamento corrente no README (privado).
- Repositórios renomeados: `puncenadora` → `punching-machine`, `puncenadora-retrofit` → `punching-machine-retrofit`,
  `puncenadora-retrofit-public` → `punching-machine-retrofit-public` (o GitHub redireciona os nomes antigos).
- Repositório de novo privado; cópia pública sem preços gerada para `puncenadora-retrofit-public`
  (gerada por um script a cada push para `main`).
- Pedidos orçamentos de servomotores e servodrives à Delta, Xinje e Leadshine: `servo-quotes.md` (pedido, estado,
  candidatos Delta ASDA-B3 400 V, incompatibilidade Leadshine 220 V / 400 V). Adicionada a questão em aberto 12.
- O 7.º eixo será tratado pelo PLC. Questão em aberto 2 atualizada.
- Repositório criado: proposta do fornecedor (PDF + transcrição), lista de materiais com as nossas alterações
  (AXBB-E, PC com Windows 10 e placa de rede de 4 portas, sem cabo DB25), requisitos do PC, notas sobre a AXBB-E a
  partir do manual, questões em aberto para o fornecedor.
