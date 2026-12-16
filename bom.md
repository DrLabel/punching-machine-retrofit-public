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
| Motion software licence | **Mach3** (ArtSoft), the vendor's choice (WhatsApp 2026-12-01, again 2026-12-09). Without a licence file Mach3 runs in demo mode (500-line G-code limit); commercial use needs one licence per machine ([Mach3 page](https://www.machsupport.com/software/mach3/), read 2026-12-09). Link to the AXBB-E presumably through CNCdrive's UCx00 plugin for Mach3 (product page, see [`axbb-e.md`](axbb-e.md); to confirm, open question 1); KaraCNC licence: open question 1 | 1 | list price on the [Mach3 shop](https://www.machsupport.com/shop/mach3/) (SKU M3-M300, read 2026-12-09); not included in the vendor support: bought separately (vendor, WhatsApp 2026-12-01) |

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
| USB to RS485 converter | for the PC–PLC Modbus RS485 link, suggested by the vendor (WhatsApp 2026-12-01); not needed if the PLC is on Modbus TCP | 1 | to quote; model to agree with the vendor |

## Electrical (kept from the vendor list)

| Item | Spec | Qty | Status |
| --- | --- | --- | --- |
| Opto-isolator module | 8 channels; chosen: PC817 8-channel module, input 3.3–24 V, output 3.3–30 V, 10 mA max; for signal conversion only (now: PNP sensors into the NPN PLC inputs), not for step/dir or loads above 10 mA *(inference)* ([Amazon.es B09TK1HM63](https://www.amazon.es/dp/B09TK1HM63), seller DAOKAI EU, fulfilled by Amazon, read 2026-12-01) | 2 | priced; needed for any PNP sensors: the vendor's PLC has NPN inputs and the PC817 modules convert PNP signals to NPN (vendor, WhatsApp 2026-12-10); sensor polarity still to measure; check the input margin (rated 3.3–24 V, a 24 V supply can be higher) and the PLC input current against the 10 mA output limit *(inference)* |
| Relay block | Omron G6B-4BND (chosen: **G6D-F4PU DC24**, 24 V DC coil, instead of the G6B-4BND DC24; [Mouser](https://pt.mouser.com/ProductDetail/Omron-Automation-and-Safety/G6D-F4PU-DC24), 2026-12-02) | 3 | priced (Mouser); the vendor confirmed the G6D-F4PU DC24 will work, as would any relay block with a 24 V DC coil (WhatsApp 2026-12-02); still check the common polarity against the NPN (sinking) PLC outputs, and the contact rating |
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
| Circuit breakers / fuses for the 7 drives | per the Xinje DS5L2 manual, see [Drive protection](#drive-protection-xinje-offer-302247) below | 7 sets | models defined for offer 302247; protection of the control supplies still to define; also check the existing machine feed |
| Mains filters / line reactors | per drive manual | TBD | to define |
| Braking resistors | per drive manual and axis load | TBD | to define |
| Guarding: light curtain or fixed guards at the punch, guard/door interlocks | — | TBD | to define (open question 9) |
| Drive STO / enable wiring into the safety relay | per drive manual | 7 | to define (open question 9) |
| Holding-brake supply and control | for any motor with a brake (the vendor's 3 kW motor has one, [`servo-quotes.md`](servo-quotes.md#leadshine-voltage-mismatch)) | TBD | not needed per the vendor (WhatsApp 2026-12-01); confirm for the punch depth axis, identified as such only on 2026-12-14 |
| Hardwired overtravel limit switches | reuse existing ones? | TBD | to define (open question 8) |
| Step/dir line drivers (5 V single-ended → differential) | only if the drives need differential inputs (open question 3) | TBD | to define |

### Drive protection (Xinje offer 302247)

Recommended per drive in the DS5L2 user manual §1.5 (printed pp. 15–17, `datasheets/xinje-DS5L2-user-manual.pdf`),
for the drives in offer 302247: 5 × DS5L2-41P5 (1.5 kW, 380 V class, rated 5.5 A) and 2 × DS5L2-43P0 (3.0 kW,
rated 11 A). The manual lists a fuse and a circuit breaker for each drive. A common arrangement is a 3-pole breaker per drive
(overload, short circuit and isolation), with optional aR semiconductor fuses between the breaker and the drive to
protect its rectifier; aR fuses protect against short circuit only, so used alone they leave the cable without
overload protection. The final choice is for the qualified electrician *(inference)*.

| Item | Model (manual) | Qty | Status |
| --- | --- | --- | --- |
| Circuit breaker, 1.5 kW drives | Chint NXB-63 3P C10 (p. 16) | 5 | to quote; any 3-pole C10 MCB of the same rating should do *(inference)* |
| Circuit breaker, 3 kW drives | Chint NXB-63 3P C16 (p. 16) | 2 | to quote; any 3-pole C16 MCB of the same rating should do *(inference)* |
| Semiconductor fuse, 1.5 kW drives (3 per drive) | Bussmann FWP-10B (p. 15); European 14 × 51 mm equivalent FWP-10A14F *(inference: same series and rating, ferrule body; part number and I²t to check)* | 15 | to quote; only if fuses are used |
| Semiconductor fuse, 3 kW drives (3 per drive) | Bussmann FWP-20B (p. 15); 14 × 51 mm equivalent FWP-20A14F (aR, 700 V) *(inference: same series and rating, ferrule body; I²t to check against the drive, ask Xinje)* | 6 | indicative price: Farnell Austria, ex VAT, 1+, in stock (https://at.farnell.com/en-AT/eaton-bussmann-series/fwp-20a14f/fuse-20a-semiconductor-hi-speed/dp/1701392, read 2026-12-14); only if fuses are used |
| 3-pole fuse holders, 14 × 51 mm, for semiconductor fuses | rated for 690 V aR 14 × 51 mm fuses | 7 | to define; only if fuses are used |
| Contactor per drive (if one per drive) | Schneider LC1D09 (1.5 kW), LC1D18 (3 kW) (p. 16) | 5 + 2 | to define; one main contactor for all drives may be used instead (Main contactor row in the table above) |
| EMC filter per drive | FN3287-10-44-C28-R65 (1.5 kW), FN3287-16-44-C33-R65 (3 kW), maker printed "Shawerner", i.e. Schaffner *(inference)*; alternative FT430-10 / FT430-20, printed "Fiott" (p. 17) | 5 + 2 | to define (row "Mains filters" above) |

The FWP-10B and FWP-20B named in the manual are North American stud-mount fuses; only their 14 × 51 mm
ferrule versions are listed here for a European DIN-rail panel *(inference)*. With offer 302249 (220 V class) the
manual gives FWP-20B and NXB-63 3P C20 for the DS5L2-21P0 (pp. 15–16); the DS5K2-22P6 is not in our documents, and a
single-phase supply would change the breakers and filters (see [`servo-quotes.md`](servo-quotes.md#checked-against-the-fanuc-motors-and-the-xinje-manual)).

### Motor couplings (Xinje offer 302247)

On the small axis photographed on 2026-12-15 (α6/2000 mounted under a Bonfiglioli gearbox) the motor drives the
gearbox through a **KTR ROTEX GS 24/28** backlash-free jaw coupling; the other axes are still to check:
`photos/small-axis-a6-motor-and-coupling.jpg`,
`photos/rotex-gs-24-28-marking.jpg`. The gearbox-side hub (keyed) and the red
spider stay. Only the **motor-side hub** changes, because the FANUC shafts are Ø16 taper 1:10 and the Xinje shafts are
straight with a key: **Ø22** on the 1.5 kW MS6G-130 (DS5L2 manual p. 36) and **Ø28** on the 3 kW MS6S-130 (MS6S-130
catalogue p. 1). "24/28" on the hub ring is read as size 24, maximum bore 28 mm *(inference)*; KTR lists Ø28 as the
largest bore of size 24 for hub types 1.0 and 2.6, so the big-axis hub is at the limit (KTR ROTEX GS catalogue,
https://docs.rs-online.com/4d73/A700000006970246.pdf, read 2026-12-15). Torque: the GS 24 with the 98 Sh A spider is
rated 60 N·m (120 N·m maximum, same catalogue); the largest Xinje peak is 29.4 N·m (MS6S-130, catalogue p. 1), about
what the FANUC motors already put through these couplings. Hub type 2.6 (clamping, double slotted, with keyway) is suggested: KTR describes type 1.0 (keyway and
setscrew) as not suitable for backlash-free transmission with heavily reversing operation (KTR catalogue, via
MISUMI, https://cz.misumi-ec.com/vona2/detail/221303603156, read 2026-12-15). The motor bodies are shorter than the
FANUC ones (133.5 / 202.8 mm against 259 / 322 mm), so they fit in the same place
([servo-quotes.md](servo-quotes.md#original-motors-fanuc-compared-with-the-proposals)).

Shaft length: the motor bolts under a thick aluminium plate and the shaft passes through it to the coupling (photo).
The FANUC shaft stands 58 mm out of the flange (FANUC manual pp. 132 and 194); the Xinje shafts stand 55 mm (MS6G-130,
DS5L2 manual p. 36) and 63 mm (MS6S-130, catalogue p. 1). So the hub sits about 3 mm lower on the small axes and has
5 mm more shaft on the big axes *(inference: plate thickness and present hub position not measured)*. Before ordering,
measure on each axis how far the shaft enters the present hub and the gap between the two hubs: the new hub must take
enough of the keyed shaft, and the shaft end must stay clear of the spider and the other hub (on the big axes trim
the gap with the hub position, or with a thinner spacer under the motor if needed).

| Item | Model | Qty | Status |
| --- | --- | --- | --- |
| Motor-side hub, small axes (Ø22 keyed shaft) | KTR ROTEX GS 24 AL-H, hub 2.6, Ø22 H7 with keyway, KTR no. 550247152249 | 5 | indicative: Rubix UK, ex VAT, usually 14 working days (https://uk.rubix.com/en/rotex-gs-24-al-h/p-G1184000729, read 2026-12-15); first check that all 5 small axes use the GS 24 |
| Motor-side hub, big axes (Ø28 keyed shaft) | KTR ROTEX GS 24, hub 2.6, Ø28 H7 with keyway (sold as "ROTEX GS 24-2.6-28MM", https://acorn-ind.co.uk/p/ktr/backlash-free-jaw-couplings/rotexgs24-2.6-28mm-hub-ktr, read 2026-12-15) | 2 | indicative: Acorn Industrial page, read 2026-12-15; first check the coupling on the 2 big axes (αL9/3000): if it is not a GS 24, both hubs and the spider change |
| Spare spider | KTR ROTEX GS 24, 98 Sh A-GS (red) | 0–7 | only if the old spiders are worn or hard *(inference: colour read from the photos)* |

Still to check on the machine: the coupling on every axis (size marked on the hub ring), the length of the present
motor-side hub, how far the shaft enters it and the gap between the hubs (see "Shaft length" above). Prices are
indicative and not in any total.

## Removed

| Item |
| --- |
| Mach3 5-axis interface board (vallder.com) |
| DB25 male-female cable, 3 m |
| Dell Optiplex 780 |

