# Machine sensors — Tecnotransfer 15 SR

Inventory of the machine's sensors and limit switches, from two sources:

- **OM** — operator's manual, chapters 11–15, printed pages 109–128, kept here as
  `manuals/tecnotransfer-15sr-operator-manual-p109-128-sensors.pdf`. Cited as "OM p.<printed page>".
- **EM** — electrical drawings "Schemi elettrici Tecnotransfer 15SR" (Tecnology Genova, 1997), 52 scanned pages, kept in
  the machine repository `DrLabel/punching-machine` as `manuais/Punconadora-Manual-Eletrico.pdf`. Cited as
  "EM sheet <n>"; the PDF page is sheet − 2 (sheet 45 = PDF page 43). Sheets read visually on 2026-12-10.

Conventions:

- **Input** = Fanuc PMC input address `X<byte>.<bit>`; the diagnosis number (DGN/DGNS) is the same (EM sheet 51:
  `X00 = DGN 000`). The OM writes "DGNS 4.3" for `X4.3`.
- **Code** = Tecnology part code from the EM parts lists (`800.660.xxx` …).
- **C axis ON / T axis ON** = logic state the OM expects with that axis selected; a mismatch raises the "faulty sensor"
  alarms of OM chapter 15.
- **Bypass** = diagnosis bit that bypasses the sensor check (OM p.112–113, p.121–122; shows alarm 2014
  `SENSOR BYPASS ON`). Bypassing can cause mechanical damage (OM p.112): listed for diagnosis only.
- Models are written as printed; the probable real part number is in brackets where the print is clearly a typo
  (letter O for digit 0, "/" for "-") *(inference)*.

## Electrical type (all proximity sensors)

Every proximity sensor drawn in the EM is a **3-wire 24 V DC** sensor: +24 V, 0 V and a signal wire (EM sheets 44–50).
Cable colours change from cable to cable and connector to connector (black is 0 V on EM 44 and on the die
connector of EM 47): always go by the wire number. Only the sensor leads follow the usual brown +24 V, black output,
blue 0 V (EM 44, typical sensor). **PNP or NPN is not stated** anywhere.
The typical sensor drawing on EM sheet 44 (brown +, black output through a load, blue −) suggests the load is
between output and 0 V, i.e. PNP *(inference)*. Measure one sensor before wiring it to new inputs (output goes to
+24 V when on = PNP).

The X/Y limit switches are mechanical micros (EM sheets 42–43), not proximity sensors.

## Summary

| # | Sensor | Make and model | Code | Contact | Input | Sources |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Fork, punch, right (FPDX) | Contrinex DW-AD-503-C8 | 800.660.130 | NO | X4.3 | OM p.109; EM 46, 51 |
| 2 | Fork, punch, left (FPSX) | Contrinex DW-AD-503-C8 | 800.660.130 | NO | X4.6 | OM p.109; EM 46, 51 |
| 3 | Fork, die, right (FMDX) | Contrinex DW-AD-503-C8 | 800.660.130 | NO | X6.6 | OM p.109; EM 46, 51 |
| 4 | Fork, die, left (FMSX) | Contrinex DW-AD-503-C8 | 800.660.130 | NO | X0.7 | OM p.109; EM 46, 51 |
| 5 | Punch dowels (STP / SBTS) | Balluff BES-516-347-MOY [BES 516-347-M0Y] | 800.660.080 | NO | X2.4 | OM p.109; EM 47, 51 |
| 6 | Punch cylinder (SCP) | Balluff BES-516-347-MOY [BES 516-347-M0Y] | 800.660.080 | not stated | X6.3 | OM p.110; EM 47, 51 |
| 7 | Die cylinder up (SCMS / SCM sup.) | Siemens 3RG4011/OBBOO [3RG4011-0BB00] | 800.660.060 | NO | X0.4 | OM p.110; EM 47, 51 |
| 8 | Die cylinder down (SCMI / SCM inf.) | Siemens 3RG4011/OBBOO [3RG4011-0BB00] | 800.660.060 | NO | X6.7 | OM p.110; EM 47, 51 |
| 9 | Die dowels (STM / SBTI) | Balluff BES-516-324-EOC 03 [BES 516-324-E0-C-03] | 800.660.090 | not stated | X4.4 | OM p.110; EM 47, 51 |
| 10 | Cam reel: top dead centre (SPMS) | Siemens 3RG4012/3AB00 [3RG4012-3AB00] | 800.660.110 | NO | X19.5 | OM p.115; EM 45, 52 |
| 11 | Cam reel: repositioning | Siemens 3RG4012/3AA00 [3RG4012-3AA00] | 800.660.110 | NC | not on EM 51–52 | OM p.115; EM 45 |
| 12 | Cam reel: 310 speed stop | Siemens 3RG4012/3AA00 [3RG4012-3AA00] | 800.660.110 | NC | not on EM 51–52 | OM p.115; EM 45 |
| 13 | Cam reel: 480 speed stop | Siemens 3RG4012/3AA00 [3RG4012-3AA00] | 800.660.110 | NC | not on EM 51–52 | OM p.115; EM 45 |
| 14 | Cam reel: interpolation | Siemens 3RG4012/3AB00 [3RG4012-3AB00] | 800.660.110 | NO | not on EM 51–52 | OM p.115; EM 45 |
| 15 | Collapsible table A (`SPTS`) | Balluff BES-516-383-ES-C-S4 | — | NO | X17.5 | OM p.117; EM 49, 51 |
| 16 | Collapsible table B (`SPTA`) | Balluff BES-516-383-ES-C-S4 | — | NO | X21.7 | OM p.117; EM 49, 52 |
| 17 | T1 magazine zero (`*DECT1`, "OT1") | not given | — | not stated | X0.6 | EM 46, 48, 51 |
| 18 | T2 magazine zero (`*DECT2`, "OT2") | not given | — | not stated | X2.6 | EM 46, 48, 51 |
| 19–21 | Moving-table dragger, sensors 1–3 | not given; same code as #5–6 *(inference: Balluff BES 516-347-M0Y)* | 800.660.080 | not stated | not identified | EM 44 |
| 22 | Off-cuts box sensor | not given (photoelectric? *(inference)*) | — | not stated | not identified | EM 50; OM p.121, p.128 |
| 23–26 | X limit switches: +X, −X, "0"X, emergency X | micro | 800.280.000 | NC | see §6 | EM 42, 51 |
| 27–31 | Y limit switches: +Y, −Y, "0"Y, emergency Y, pre-slowdown Y | 5-micro box | 812.090.000 | NC (pre-slowdown NO) | see §6 | EM 43, 51 |

31 devices: 22 three-wire 24 V DC sensors (16 with a model in the OM; the off-cuts sensor is probably photoelectric and the
T1/T2 zero sensors' type is not shown) and 9 micro switches, plus the level, pressure and thermal switches of §7.

## 1. Tool clamping forks (OM p.109; EM sheet 46)

Four Contrinex DW-AD-503-C8, code 800.660.130, normally open, sensing distance about 3 mm. Two on the upper magazine
(punch), two on the lower magazine (die). They switch on pins fixed to the forks when the forks are closed. Each
pair goes through an 8-pin connector on the structure (EM 46). Punch: +24 V wire 69, 0 V wire 72, signals wire 71
(pin 3) and wire 70 (pin 4). Die: +24 V wire 33, 0 V wire 36, signals wire 35 (pin 3) and wire 34 (pin 4).

| Fork | Input | C axis ON | T axis ON | Bypass | Alarm when faulty |
| --- | --- | --- | --- | --- | --- |
| Punch right (FPDX, `SFP dx` 143) | X4.3 | 0 | 1 | D598.3 | 1012 |
| Punch left (FPSX, `SFP snx` 144) | X4.6 | 0 | 1 | D598.2 | 1013 |
| Die right (FMDX, `SFM dx` 145) | X6.6 | 0 | 1 | D598.1 | 1010 |
| Die left (FMSX, `SFM snx` 146) | X0.7 | 0 | 1 | D598.0 | 1011 |

Alarms 1010–1013 (OM p.125–126): the fork did not close under the head with the T axis on, or did not open with the
C axis on. Reset: fix the fork, hold FEED STOP about 3 s, then CYCLE START.

## 2. Dowels and cylinders (OM p.109–110; EM sheet 47)

Sensor positions: OM p.111 (head drawing) and EM 47 (side view of punch and die).

| Sensor | What it checks | Model / code | Input | C axis ON | T axis ON | Bypass | Alarm |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Punch dowels (STP, `SBTS` 142, EM wire 38) | Upper tool clamped in the right position in the head | Balluff BES 516-347-M0Y / 800.660.080 | X2.4 | 1 | 0 | D598.5 | 1021 "BTS" |
| Punch cylinder (SCP, `SCP` 148, EM wire 39) | Upper tool clamped (like the dowels) | Balluff BES 516-347-M0Y / 800.660.080 | X6.3 | 0 | 1 | D598.6 | 1020 "CP" |
| Die cylinder up (SCMS, `SCM sup.` 147, EM wire 43) | Cylinder at the top | Siemens 3RG4011-0BB00 / 800.660.060 | X0.4 | 0 | 1 | D598.4 | 1022 "CMS" |
| Die cylinder down (SCMI, `SCM inf.` 150, EM wire 44) | Cylinder at the bottom | Siemens 3RG4011-0BB00 / 800.660.060 | X6.7 | 0 | 1 | D599.2 | 1016 "CMI" |
| Die dowels (STM, `SBTI` 141, EM wire 42) | Lower tool clamped | Balluff BES 516-324-E0-C-03 / 800.660.090 | X4.4 | 1 | 0 | D598.7 | 1023 "BTI" |

- The EM signal names confirm that alarm 1021 "BTS" is the punch dowels sensor and 1023 "BTI" the die dowels sensor
  (`SBTS` = X2.4, `SBTI` = X4.4 on EM 51).
- Die cylinder: the OM text says the cylinder must be all the way down with the T axis ON and all the way up with the
  C axis ON, so the two sensors should read opposite states. The OM table (copied above) prints the same states for
  both rows. Check on the machine before using it for PLC logic.
- Alarms 1020–1023 and 1016 (OM p.126–127): tool not correctly clamped or cylinder not in position; reset with FEED
  STOP about 3 s.

## 3. Stop, repositioning, interpolation and top dead centre (OM p.115–116; EM sheet 45)

Five proximity sensors on a bracket on the right side of the machine (front view), facing a 5-track cam reel
("rocchetto a 5 piste") that turns with the press. Cams are adjusted so the head stops exactly at top or bottom
dead centre (OM p.116 shows the cam positions with the head at HDC).

| OM pos. | OM name | EM name | Contact | Siemens model (OM) | OM wire | EM terminals (+24 / signal / 0 V) | Input |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Top dead centre (HDC) | Sensore P.M. Sup. | NO | 3RG4012-3AB00 | 149 | 22 / 23 / 24 | X19.5 `SPMS` (149) |
| 2 | Repositioning | Sensore Rip. | NC | 3RG4012-3AA00 | 135 | 19 / 20 / 21 | not on EM 51–52 |
| 3 | 310 speed stop | Sensore Velocità 310 | NC | 3RG4012-3AA00 | 134 | see note | not on EM 51–52 |
| 4 | 480 speed stop | Sensore Velocità 480 | NC | 3RG4012-3AA00 | 133 | see note | not on EM 51–52 |
| 5 | Interpolation | Sensore Interp. | NO | 3RG4012-3AB00 | 139 | 28 / 29 / 30 | not on EM 51–52 |

- EM 45 also lists the speed sensors as "Sensore B.V" (terminals 46 / 47 / 48) and "Sensore A.V" (25 / 26 / 27), NC.
  B.V / A.V are presumably low / high speed, i.e. 310 / 480 *(inference)*. The EM 45 reel drawing (top row: HDC, 310,
  interpolation; bottom row: 480, repositioning) matches OM positions 1/3/5 on top and 2/4 below.
- Not to be confused with `SV480` (wire 5, X14.2) and `SV310` (wire 6, X14.3) on EM 51 and the lamps `L480`/`L310`
  (Y84.4/Y84.5, EM 53): by their wire numbers these are the speed selection, not the cam sensors *(inference)*.
- The EM parts list gives all five the same code (800.660.110) and calls them all "NC", while the drawing and the OM
  show 2 NO and 3 NC. The OM model numbers differ (3AB00 vs 3AA00), so the NO/NC split of the OM is taken as correct
  *(inference)*.
- HDC = X19.5 is confirmed twice: EM 52 names X19.5 `SPMS (149)` and OM wire 149 is the HDC sensor; alarm 1025
  "punch out of HDC range" (OM p.127) is raised when X19.5 is not 1 at a tool change.
- The other four (wires 133–139) are not among the PMC inputs of EM 51–52. They presumably go to the press/clutch
  control rather than the PMC *(inference)*; trace them before the retrofit.
- "310" and "480" are presumably the two press speeds in strokes per minute; repositioning and interpolation are the
  parts of the stroke where the sheet may move *(inference)*. In the retrofit the punch stroke
  presumably stays mechanical (flywheel and clutch) *(inference)*, handled through the vendor's PLC (vendor, WhatsApp
  2026-12-07); the 7th servo only sets the
  punch depth. These cam sensors are therefore presumably still needed *(inference)*: confirm with the vendor.

## 4. Collapsible table (OM p.117–120; EM sheet 49)

Two Balluff BES-516-383-ES-C-S4, normally open, read the compound movement of the collapsible table (up-down and
forward-backward electrovalves). The OM names them A and B and gives the inputs: **A = X17.5** (`SPTS` 170 on EM 51)
and **B = X21.7** (`SPTA` 169 on EM 52).

**Which sensor is which is not settled.** EM 49 has two notes: "NOTA A: sensore cilindro tutto salito — quando questo
avviene il segnale va a 1" (A = cylinder fully up) and "NOTA B: sensore pianetto tutto avanti — il segnale è a 1"
(B = table fully forward). The names `SPTS`/`SPTA` fit the same reading (S = salito, A = avanti) *(inference)*. The OM
state table below, read literally, suggests the opposite (B goes to 1 when the table comes level; A goes to 0 when it
withdraws). Confirm on the machine: move the table and watch DGN 17.5 and 21.7.

Connectors (EM 49): "salita-discesa" +24 V red wire 76 (pin 1), 0 V green wire 78 (pin 3), signal black (pin 2, no wire
number), white wire 77 on pin 4; "avanti-indietro" +24 V wire 73, 0 V wire 75, signal black (pin 2), white wire 74 on
pin 4. That the "cylinder up" sensor is on the "salita-discesa" connector is an *(inference)* from the names.

| Condition | A (X17.5) | B (X21.7) |
| --- | --- | --- |
| Rest (table down) | 1 | 0 |
| M81 rise: table level with the table tops | 1 | 1 |
| M81 end: table withdrawn towards the throat | 0 | 1 |
| M80 descent: table moved out to its stop | 1 | 1 |
| Back at rest | 1 | 0 |

- **M81 (rise):** with A = 1 the UP-DOWN valve is energised. When the table is level B goes 0 → 1 and the
  FORWARD-BACKWARD valve is energised; the table withdraws and A goes to 0.
- **M80 (descent):** starts from A = 0, B = 1. B releases the FORWARD-BACKWARD valve; at the stop A releases the
  UP-DOWN valve; back at rest B returns to 0.
- Safety (EM 49): with the safety active (D597.6 = 0) relay RSP (MK2P 24 V DC, driven by Y86.5) stays off until the
  table is at rest, so the CNC cannot be switched off before that. Alarm 2015 (OM p.126): loading tools in JOG with
  the SJT key on and the table not at rest. Stored rest condition: D595.2 (OM p.121).

## 5. Other sensors (EM only)

| Sensor | What the EM shows | Input |
| --- | --- | --- |
| T1 magazine zero ("OT1") | Connector "sensore 0 T1": 24 V red wire 13, signal black 14, 0 V green 15 (EM 48). EM 46 marks `OT1 = X0.6` on the die side. Reference of the T1 tool magazine. | X0.6 `*DECT1` (125) |
| T2 magazine zero ("OT2") | Connector "sensore 0 T2": wires 16 / 17 / 18 (EM 48); `OT2 = X2.6` on the punch side (EM 46). | X2.6 `*DECT2` (126) |
| Moving-table dragger, sensors 1–3 | "Trascinatore piani mobili": three proximity sensors on one 4-pin connector, +24 V wire 89, output wire 90, 0 V wire 91 (EM 44). The three outputs are wired in parallel on wire 90, so the controller sees one signal and cannot tell the sensors apart. Function not described. Code 800.660.080, the same as the punch dowel and cylinder sensors. | not identified |
| Off-cuts box ("recupero sfridi") | Rectangular sensor with a 6-pin connector: +24 V pin 1 (wire 1), signal pin 5 (wire 2), 0 V pin 2 (wire 3) (EM 50). Box full → alarm 2033 (OM p.128); bypass D597.5. Shape suggests a photoelectric sensor *(inference)*. | not identified |

## 6. X and Y limit switches (EM sheets 42–43)

| Switch | Type | EM terminals / wire | Input (EM 51, by name) |
| --- | --- | --- | --- |
| +X | micro, NC (code 800.280.000) | 63 / 64 → wire 136 | not on EM 51–52 |
| −X | micro, NC | 65 / 66 → wire 137 | not on EM 51–52 |
| "0"X (reference) | micro, NC | 67 / 68 → wire 123 | X0.5 `*DECX` (123) |
| Emergency X | micro, NC | 61 / 62 → wire 153 | emergency chain *(inference)* |
| +Y | micro, NC (5-micro box, code 812.090.000) | 51 / 52 | not on EM 51–52 |
| −Y | micro, NC | 53 / 54 | not on EM 51–52 |
| "0"Y (reference) | micro, NC | 49 / 50 | X2.5 `*DECY` (124) *(inference by name; EM 43 gives no wire number)* |
| Emergency Y | micro, NC | 57 / 58 | emergency chain *(inference)* |
| Pre-slowdown Y | micro, NO | 55 / 56 | not identified |

The Fanuc overtravel inputs X0.0 `*+LX`, X0.1 `*-LX`, X2.0 `*+LY` and X2.1 `*-LY` carry no wire number on EM 51 and
are marked "24CN", like `*+LT`, `*-L4` and `*RILK`: they look tied to +24 V *(inference)*. The ±X/±Y micros
(wires 136/137 …) therefore presumably act in the hardware/emergency chain; trace them on the M18/M20 sheets. Only
"0"X is confirmed: wire 123 = `*DECX` (123).

The X and Y position comes from incremental encoders (OM p.125, alarm 2007); in the retrofit the servo encoders
replace them *(inference)*.

## 7. Level, pressure and thermal switches (OM chapters 14–15; no model given)

| Switch | Purpose | Diagnosis / input | Alarm | Source |
| --- | --- | --- | --- | --- |
| Dowels electrovalve oil level | Lube oil at minimum | bypass D595.3 | 1037 | OM p.121, p.128 |
| Clutch electrovalve oil level | Lube oil at minimum | bypass D595.4 | 1036 | OM p.121, p.128 |
| Dowels electrovalve air pressure | Air pressure | bypass D595.5 | — | OM p.121 |
| Nibbling oil tank float (electropump) | Oil at minimum level | X12.0 | 2003 (1003 in the OM p.123 table) | OM p.123–124 |
| Motor thermal switches (clutch/brake, electropump) | Motor protection tripped | X14.7 | 2002 (1002 in the OM p.123 table) | OM p.123–124 |
| Safety guard cells (optional) | Work-area guarding | — | 2034 | OM p.128 |

X12.0 is `CIEP` and X14.7 `TERM` on EM 51, consistent with the OM.

## Retrofit notes

- **Inputs.** 31 devices (§1–6), but fewer PMC signals: the three dragger sensors share one wire, the emergency micros
  are in the emergency chain and the ±X/±Y micros and four cam sensors are not PMC inputs today. 16 PMC sensor
  inputs are traced (§1–6: forks 4, dowels and cylinders 5, HDC, table 2, T1/T2 zero 2, "0"X and "0"Y) plus the switches in §7, before console keys and servo alarms.
  This supports the point in [`axbb-e.md`](axbb-e.md) that most machine I/O will go through the vendor's PLC (open
  question 4).
- **Electrical.** All proximity sensors are 3-wire 24 V DC; output polarity to measure (see above). The vendor's PLC
  has NPN inputs: PNP sensors need the PC817 modules in [`bom.md`](bom.md) in between to convert the signals to NPN
  (vendor, WhatsApp 2026-12-10).
- **Homing.** The C axes (index stations) have no zero sensor; on the die side the user sees no place for one (WhatsApp
  2026-12-07).
  The vendor's options (WhatsApp 2026-12-07): reference each station once and let Mach3 keep the position (a proper
  shutdown saves it; it is lost after a crash, a power failure or an operator mistake), correct with the encoder index
  pulse, or fit a proximity or reflective sensor on the rotating
  part; the punch up/down sensors do not give the rotational position. Note: "0"X and "0"Y (§6) and the T1/T2 zero
  sensors (§5) are reference switches; the vendor was told only T has one, so tell him about "0"X/"0"Y.
- **Not yet traced.** Inputs of the four cam sensors other than HDC, the dragger sensors, the off-cuts sensor and the
  Y pre-slowdown switch. Connector sheets EM 21–25 (M1, M2, M18, M19, M20) are the next place to look.
- **Reuse.** Open question 8 in [`open-questions.md`](open-questions.md) asks which existing sensors are reused. This
  list is the inventory to send with it, after the work is awarded.
