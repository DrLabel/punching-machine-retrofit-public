# Bill of materials

Vendor list: `vendor/proposal.md`.
Status: `to quote` → `quoted` → `ordered` → `received`.

## Our changes to the vendor list

| Change | Why |
| --- | --- |
| Mach3 5-axis parallel-port board → **CNCdrive AXBB-E** | Ethernet motion controller with its own pulse generation (400 kHz) instead of the PC parallel port; isolated I/O; works on Windows 10. See [`axbb-e.md`](axbb-e.md). |
| Dell Optiplex 780 → **newer PC with Windows 10** | The 780 is a 2009 Core 2 platform. See [`pc-spec.md`](pc-spec.md). |
| **+ 4-port network card** | Required by the user (see open question 5 for what each port is for). |
| **No DB25 parallel cable** | Not needed with the Ethernet AXBB-E (vendor agrees). |

## Motion

| Item | Model | Qty | Status |
| --- | --- | --- | --- |
| AC servo motor 1.5 kW | Leadshine ELM2M-1500LB130F-H | 5 | to quote |
| AC servo motor 3 kW | Leadshine ELM2L-3000LA130ET-H | 2 | to quote |
| AC servo drive 1.5 kW | Leadshine EL7-RS1500PT | 5 | to quote |
| AC servo drive 3 kW | Leadshine EL7-RS3000PT | 2 | to quote |
| Motor + encoder cables | — | 7 | to quote (length?) |
| Motion controller / breakout | **CNCdrive AXBB-E** | 1 | quoted ([CNCdrive webshop](https://shop.cncdrive.com/index.php?productID=965), in stock, 2026-12-01; see [`axbb-e.md`](axbb-e.md)) |
| Motion software licence | UCCNC (licence key file per device) or other — see open question 1 | 1 | to confirm |

Servo motors, drives and cables: quotes requested from Delta, Xinje and Leadshine on 2026-12-01; see
[`servo-quotes.md`](servo-quotes.md). The budget in the README now uses the Xinje offer 302247 (7 sets, MS6S/MS6G motors,
DS5L2 drives, 5 m cables); the rows above stay as the vendor listed them until a supplier is chosen. The Leadshine 1.5 kW motor in the vendor list is 220 V while its drive is 400 V
(open question 12).

7 servo axes, but the AXBB-E controls at most 6 axes (manual §1). **Decided 2026-12-01: the 7th axis is handled by
the PLC** (so up to 6 remain on the AXBB-E). Whether the vendor PLC has a pulse output for that servo drive is open
question 2.

## PC

| Item | Model | Qty | Status |
| --- | --- | --- | --- |
| Control PC, Windows 10 | see [`pc-spec.md`](pc-spec.md) | 1 | to quote |
| 4-port Gigabit NIC | e.g. Intel I350-T4 (PCIe) | 1 | to quote |
| Windows 10 licence | IoT Enterprise LTSC 2021 recommended | 1 | to quote; buy with the PC (see [`pc-spec.md`](pc-spec.md)) |

## Electrical (kept from the vendor list)

| Item | Spec | Qty | Status |
| --- | --- | --- | --- |
| Opto-isolator module | 8 channels; chosen: PC817 8-channel module, input 3.3–24 V, output 3.3–30 V, 10 mA max; for 24 V inputs into 5 V logic only, not for step/dir or loads above 10 mA *(inference)* ([Amazon.es B09TK1HM63](https://www.amazon.es/dp/B09TK1HM63), seller DAOKAI EU, fulfilled by Amazon, read 2026-12-01) | 2 | priced; still to confirm it is needed (AXBB-E has isolated I/O) |
| Relay block | Omron G6B-4BND (chosen: **G6D-F4PU DC24**, 24 V DC coil, instead of the G6B-4BND DC24; [Mouser](https://pt.mouser.com/ProductDetail/Omron-Automation-and-Safety/G6D-F4PU-DC24), 2026-12-02) | 3 | priced (Mouser); check input polarity (NPN/PNP) and contact rating against what the vendor's wiring expects |
| 5 V DC power supply | 10 A | 1 | to quote (also powers the AXBB-E logic, 5 V only) |
| 24 V DC power supply | 20 A | 1 | to quote (also powers AXBB-E isolated I/O, 12–24 V) |
| Solid state relay | spec not given (photo: Omron G3NA-210B); chosen: **G3NA-210B-UTU AC100-240** (100–240 V AC input, [Mouser](https://pt.mouser.com/ProductDetail/Omron-Automation-and-Safety/G3NA-210B-UTU-AC100-240), 2026-12-01) | 2 | priced (Mouser, in stock); input is AC 100–240 V, confirm with the vendor how it is driven |

## Safety and power distribution (not in the vendor list)

The vendor list has no safety or protection parts. These rows are placeholders so the BOM is not read as complete;
what is needed comes from the vendor's electrical drawings and open question 9. Mains and 400 V work is for a
qualified electrician.

| Item | Spec | Qty | Status |
| --- | --- | --- | --- |
| Safety relay / safety controller | E-stop chain, stop of the punch axis. The AXBB-E charge pump output O1 can drive a relay that removes power when the software stops (manual §8.3); that is a watchdog, not a safety function, so the E-stop chain must be hardwired | 1 | to define (open question 9) |
| E-stop pushbuttons | — | TBD | to define (open question 9); check which existing ones are reused |
| Main contactor for the servo drives' power | — | TBD | to define |
| Circuit breakers / fuses for the 7 drives and the control supplies | 5 × 5.4 A + 2 × 11.9 A as listed on the Leadshine pages (see [`servo-quotes.md`](servo-quotes.md#leadshine-voltage-mismatch)); 1.5 kW drive pairing still open (question 12); input current from the drive manuals | TBD | to define; also check the existing machine feed |
| Mains filters / line reactors | per drive manual | TBD | to define |
| Braking resistors | per drive manual and axis load | TBD | to define |
| Guarding: light curtain or fixed guards at the punch, guard/door interlocks | — | TBD | to define (open question 9) |
| Drive STO / enable wiring into the safety relay | per drive manual | 7 | to define (open question 9) |
| Holding-brake supply and control | for any motor with a brake (the vendor's 3 kW motor has one, [`servo-quotes.md`](servo-quotes.md#leadshine-voltage-mismatch)) | TBD | to define (open question 7) |
| Hardwired overtravel limit switches | reuse existing ones? | TBD | to define (open question 8) |
| Step/dir line drivers (5 V single-ended → differential) | only if the drives need differential inputs (open question 3) | TBD | to define |

## Removed

| Item |
| --- |
| Mach3 5-axis interface board (vallder.com) |
| DB25 male-female cable, 3 m |
| Dell Optiplex 780 |

