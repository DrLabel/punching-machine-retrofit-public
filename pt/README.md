<!-- pt-pt: source README.md blob 0e14ad14878d175571af2165267335aea9456b36 -->
# Puncenadora retrofit — Tecnotransfer 15 SR

Planeamento e documentação de um possível retrofit do comando da puncionadora CNC Tecnotransfer 15 SR
(1998, GE Fanuc Series 0-P), usando o controlador **KaraCNC** baseado em PC de um fornecedor de retrofits remotos.

O histórico da máquina, os manuais originais, as cópias de segurança e a investigação da avaria do zero do eixo T
estão em [DrLabel/punching-machine](https://github.com/DrLabel/punching-machine) (privado). Este repositório trata
apenas do retrofit.

*Original em inglês: [README.md](../README.md) (esta versão, em `pt/README.md`, é traduzida automaticamente a partir dele).*

## Estado <a id="status"></a>

*Atualizado em 2026-12-14.* **Proposta em avaliação — ainda nada comprado.**

- [x] Recebida a lista de hardware do fornecedor (`vendor/required_hardware.pdf`), transcrita em `vendor/proposal.md`.
- [x] Decididas as nossas alterações à lista: **AXBB-E** da CNCdrive em vez da placa de porta paralela para Mach3,
      um PC melhor com Windows 10 e placa de rede de 4 portas, sem cabo paralelo DB25. Ver [`bom.md`](bom.md).
- [ ] Software de movimento: o fornecedor quer o **Mach3** (confirmado no WhatsApp em 2026-12-01; licença comprada à
      parte), presumivelmente através do plugin UCx00 da CNCdrive para a AXBB-E (a confirmar). O Mach4 não é uma conversão direta *(inferência)*; uma mudança
      posterior só depois de a máquina estar a funcionar (questão em aberto 1).
- [x] Manual da AXBB-E lido: [`axbb-e.md`](axbb-e.md). Controla no máximo 6 eixos; o plano tem 7 servos.
- [x] 7.º eixo: tratado pelo PLC (decidido em 2026-12-01), independente; é o eixo da **profundidade do punção**
      (utilizador, 2026-12-14). O golpe do punção é um mecanismo de volante e embraiagem, comandado através do PLC
      (fornecedor, 2026-12-07). Ainda por confirmar a saída de impulsos do PLC.
- [ ] Enviar [`open-questions.md`](open-questions.md) ao fornecedor **depois da adjudicação do trabalho** (decidido em
      2026-12-02) e registar as respostas. Até lá, as novas dúvidas apenas são acrescentadas à lista.
- [x] Pedidos orçamentos de servomotores e servodrives à Delta, Xinje e Leadshine (2026-12-01): [`servo-quotes.md`](servo-quotes.md).
- [ ] Receber e comparar os orçamentos dos servos. Ofertas Xinje [302247](servo-quotes.md#xinje-offer-302247) recebida
      em 2026-12-02 e [302249](servo-quotes.md#xinje-offer-302249) recebida em 2026-12-05; Delta e Leadshine ainda por responder.
- [ ] Obter orçamentos locais (AXBB-E, PC, placa de rede, material elétrico).
- [x] Opção de suporte escolhida (2026-12-02): **suporte online, do início ao fim** (não a visita ao local).
- [x] Sensores e fins de curso da máquina inventariados (2026-12-10): [`sensors.md`](sensors.md). PNP/NPN ainda por
      medir; os sensores do came exceto o do ponto morto superior, o arrastador da mesa móvel, os sensores de retalhos
      e o fim de curso de pré-abrandamento do Y ainda não associados a uma entrada.
- [ ] Receber os esquemas elétricos e as orientações de instalação dos motores do fornecedor.
- [ ] O fornecedor fica livre dos projetos atuais a partir de **fevereiro** (WhatsApp 2026-12-10). As respostas dadas no
      WhatsApp (2026-11-30 a 2026-12-10) estão registadas em [`open-questions.md`](open-questions.md).

## Oferta do fornecedor (resumo) <a id="vendor-offer-summary"></a>

| Opção | Inclui |
| --- | --- |
| Suporte online, do início ao fim | PLC pré-programado enviado pelo fornecedor, instalação e configuração do software, formação do operador, esquemas elétricos, assistência às modificações mecânicas, programação e testes do PLC — tudo online |
| Visita pessoal | O mesmo, no local |

**Escolhido em 2026-12-02: suporte online, do início ao fim.**

Os servomotores, servodrives, PC, placa de controlo de movimento, placas de interface, etc. são comprados **por nós,
localmente**, seguindo as recomendações do fornecedor. O fornecedor fornece os esquemas elétricos e as orientações de
instalação dos motores.

## Ficheiros <a id="files"></a>

| Caminho | Conteúdo |
| --- | --- |
| [`bom.md`](bom.md) | Lista de materiais: lista do fornecedor, as nossas alterações, estado |
| [`pc-spec.md`](pc-spec.md) | Requisitos do PC de controlo (Windows 10, placa de rede de 4 portas) |
| [`servo-quotes.md`](servo-quotes.md) | Orçamentos de servos: pedido, estado, ofertas Xinje 302247 e 302249 e a sua verificação, candidatos do catálogo Delta, incompatibilidade de tensão Leadshine |
| [`axbb-e.md`](axbb-e.md) | CNCdrive AXBB-E: factos do manual e o que significam para esta máquina |
| [`open-questions.md`](open-questions.md) | Questões para o fornecedor antes de gastar dinheiro |
| [`sensors.md`](sensors.md) | Sensores e fins de curso da máquina: modelo, contacto, entrada PMC, função (manual do operador + esquemas elétricos) |
| [`CHANGELOG.md`](CHANGELOG.md) | O que mudou, por data |
| [`pt/`](../README.md) | Versão em português europeu (PT-PT) do Markdown, gerada a partir do inglês; não editar à mão |

