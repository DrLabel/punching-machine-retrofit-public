<!-- pt-pt: source pc-spec.md blob da60cc49e9260246ee460e1381b0bf6df005ae0b -->
# PC de controlo <a id="control-pc"></a>

O fornecedor sugeriu um Dell Optiplex 780 usado.
Queremos algo melhor, ainda com **Windows 10**, com uma
**placa de rede de 4 portas**.

## Requisitos <a id="requirements"></a>

| Item | Requisito | Motivo |
| --- | --- | --- |
| SO | Windows 10, 64 bits | A AXBB-E suporta Windows XP, 7, 8, 8.1 e 10 (manual §4); o software do fornecedor corre em Windows. |
| Edição do Windows | **Windows 10 IoT Enterprise LTSC 2021** recomendado | O Windows 10 Home/Pro deixou de receber atualizações de segurança em outubro de 2025; o LTSC 2021 IoT tem suporte até janeiro de 2032 e não tem atualizações de funcionalidades que possam estragar a configuração CNC. Confirmar com o fornecedor que o KaraCNC corre nele. O IoT Enterprise é normalmente vendido pré-instalado através de canais OEM / embedded, não como licença de retalho, por isso convém comprá-lo com o PC (por exemplo, um PC industrial) *(inferência; confirmar com o vendedor)*. |
| CPU | Intel Core i5, 6.ª–8.ª geração ou mais recente | Mais do que suficiente para uma HMI de CNC; barato no mercado de usados. |
| RAM | 8 GB ou mais |  |
| Armazenamento | SSD, 240 GB ou mais | Arranque mais rápido, sem peças móveis numa oficina com pó. |
| Expansão | Slot **PCIe x4 ou x16** livre para a placa de rede de 4 portas | A maioria das placas de 4 portas (por exemplo, Intel I350-T4) é PCIe x4. Numa caixa SFF a placa precisa de um **suporte de perfil baixo**. |
| Rede | Placa de rede Gigabit de 4 portas + porta integrada | O manual da AXBB-E prefere uma placa de rede em PCI/PCIe para a ligação ao controlador (§4) e um IP fixo: 10.10.10.10/24 do lado do PC (§5.1.1; que este seja o endereço do PC é uma *(inferência)*, ver [`axbb-e.md`](axbb-e.md)). |
| Ecrã | Saída para o ecrã tátil/monitor do operador | Tamanho e tipo a confirmar com o fornecedor. |

Exemplos (usados, a orçamentar): Dell OptiPlex 7050 / 7060 / 7070 (MT ou SFF), HP EliteDesk 800 G3/G4,
Lenovo ThinkCentre M910/M920.

## Plano de rede (rascunho — a confirmar com o fornecedor) <a id="network-plan-draft--to-confirm-with-the-vendor"></a>

| Porta | Utilização | IP |
| --- | --- | --- |
| Integrada | LAN da oficina / internet para o suporte remoto | DHCP |
| Porta 1 da placa de rede | AXBB-E, cabo direto | estático, 10.10.10.x/24 |
| Portas 2–4 da placa de rede | A confirmar (PLC? afinação dos servodrives? reserva?) | — |

## Notas de configuração <a id="setup-notes"></a>

- Desativar a poupança de energia na porta de rede da AXBB-E, a suspensão automática e os reinícios do Windows Update durante o horário de trabalho.
- O suporte remoto precisa de uma ferramenta de ambiente de trabalho remoto acordada com o fornecedor; mantê-la desligada quando não estiver a ser usada.
