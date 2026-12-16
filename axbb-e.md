# CNCdrive AXBB-E

Ethernet motion controller and breakout board in one metal enclosure. Product page:
https://www.cncdrive.com/AXBB.html (read 2026-12-01). Webshop: https://shop.cncdrive.com/index.php?productID=965 (in
stock on 2026-12-01).
Manual: `datasheets/AXBB_E_manual.pdf`, version 1.0003. Section numbers below refer
to it.

## Facts from the manual

| Topic | Value | Source |
| --- | --- | --- |
| Interface | Ethernet, direct cable to a network card or via switch/router; standard network packets, no drivers | §1, §4 |
| Default IP | Manual gives both 10.10.10.10 (§5.1.1) and 10.10.10.11 (§5.2.1); mask 255.255.255.0; changed with `UCxxx_utility.exe` | §5 |
| OS | Windows XP, 7, 8, 8.1, 10 (32/64-bit) | §4 |
| Software | UCCNC from version 1.2105, needs a licence key file for the device; product page also lists Mach3 and Mach4 | §10, product page |
| Axes | **Up to 6 axes**; only 8 dedicated step/dir pins (4 axes) wired out, the rest by remapping pins in software | §1 |
| Step frequency | 400 kHz max | §1 |
| Step/dir outputs | Port#1 O9–O17, non-isolated TTL 0/5 V, 20 mA push/pull, referenced to the 5 V ground | §8.1.2, §9.2 |
| Isolated outputs | Port#1 pins 2–8, 10 Mbit/s optocouplers + N-channel MOSFET, up to 500 mA at up to 24 V | §8.1.1 |
| Isolated inputs | Port#2, 6 inputs, anode and cathode wired out (NPN, PNP, push-pull, switches), 2.2 kΩ series, 10–30 V | §8.1.1 |
| Extension | Port#3 IDC26, standard LPT pinout: 12 outputs + 5 inputs, non-isolated | §8.1.3 |
| Analog | 2 inputs 0–5 V (e.g. feed/spindle override pots); 1 output 0–5 V or 0–10 V by jumper J1 | §8.2 |
| Charge pump | Isolated output O1 (CHP), on only while the software is running — for a safety relay | §8.3 |
| Power | **Two supplies**: 5 V DC digital (≥ 500 mA; never more than 5 V) and 12–24 V for the isolated I/O | §7 |

Inconsistencies in the manual: two default IP addresses (above); J1 is "on = 0–10 V" in §8.2.1 but "off = 0–10 V"
in §9.4.2; §1 and §9.2 say 8 non-isolated outputs, and §9.2 names them "O9 to O17", which is 9 pins; §1 also says 8
isolated outputs, but §8.1.1 lists pins 2–8 (7) with the charge pump on O1 (§8.3). Port#1 has 17 outputs in all
(§8.1). Check on the board.

The two IP addresses most likely mean: 10.10.10.10 on the PC's network card (§5.1.1 calls it the AXBB-E address, but
it is typed into the PC's TCP/IPv4 settings) and 10.10.10.11 on the AXBB-E itself, as shown by `UCxxx_utility.exe`
(§5.2.1) *(inference)*. [`pc-spec.md`](pc-spec.md) uses 10.10.10.x on the PC side accordingly.

## What it means for this machine *(inference — to confirm with the vendor)*

- **Axis count.** The vendor list has 7 servos (5 × 1.5 kW + 2 × 3 kW). The machine has X, Y, C1, C2, T1, T2 and the
  punch depth (how far the punch enters the die; the user, 2026-12-14), i.e. 7 axes. The punch stroke itself is
  mechanical: a flywheel mechanism (vendor) with a clutch (user's photo), both WhatsApp 2026-12-07; the vendor
  handles the punching through the PLC. That it stays mechanical is an *(inference)* from the user's 2026-12-14
  description. The AXBB-E handles 6 at most. **Decided 2026-12-01: the 7th
  axis is handled by the PLC** (so up to 6 remain on the AXBB-E): the punch depth axis, as a stand-alone axis not
  synchronised with the others (open question 2). If all 6 are on the
  AXBB-E, only 4 have dedicated step/dir pins; the other 2 need pins remapped in software (§1), and which pins is
  still to confirm.
- **Step/dir wiring.** The EL7-…PT drives take pulse-train commands. The AXBB-E outputs are single-ended 5 V TTL,
  20 mA; §9.2 shows them driving the drive's optocoupler from the board's 5 V. Check the EL7 pulse input
  (differential / 5 V / 24 V) in its manual; long runs in a noisy cabinet may need differential line drivers.
- **I/O count.** 6 isolated inputs + 5 on the extension port is small for a punching machine (limits, home switches,
  tool-change and clamp sensors, pressure switches, servo alarms). Most machine I/O will presumably go through the
  vendor's PLC; the split between PC and PLC is open question 4.
- **Power.** The vendor's 5 V 10 A and 24 V 20 A supplies can feed the AXBB-E's two inputs.
- **Software.** KaraCNC must support the AXBB-E. The vendor wants Mach3 (2026-12-09). The manual covers only UCCNC
  (§10); the product page (re-read 2026-12-09) says it works with UCCNC, Mach3 and Mach4 and links a UCx00 plugin
  installer for Mach3, but gives no axis count or pin-remapping limits under Mach3. Open question 1.

## Fit with the Xinje DS5L2 drives

Checked 2026-12-02 against the Xinje offer 302247 ([`servo-quotes.md`](servo-quotes.md#xinje-offer-302247)). Sources: this
manual (sections as above) and the DS5L2 user manual
(`datasheets/xinje-DS5L2-user-manual.pdf`, printed pages). Wiring conclusions
are *(inference)* until the vendor confirms them (open questions 16–18).

| Signal | DS5L2 | AXBB-E | Fit |
| --- | --- | --- | --- |
| Pulse + direction | DIP 1–2 ON: 3.3–5 V differential, max 500 kpps; OFF (default): 24 V open collector, max 200 kpps (DIP §3.2.1 p. 45; input §3.2.2 p. 46; pulse specifications p. 124) | O9–O17 TTL 5 V push/pull, 20 mA, 400 kHz (§8.1.2, §9.2) | Yes, with DIP 1–2 ON; limit is the AXBB-E's 400 kHz |
| Servo on / alarm reset | SI1 S-ON, SI2 ALM-RST: 24 V (18–28 V), NPN or PNP (§3.2.3 p. 46–47) | Isolated outputs, MOSFET, up to 24 V / 500 mA (§8.1.1) | Yes |
| Alarm | SO2 ALM: NPN only, max 30 V / 50 mA (§3.2.4 p. 47–48) | Isolated inputs 10–30 V, NPN/PNP (§8.1.1) | Yes |
| Encoder | Closed loop in the drive | Not needed (step/dir, open loop to the drive) | Yes |

To resolve (open questions 16–18):
- **Output current:** the DS5L2 pulse input has a 150 Ω series resistor, turns on at 10 mA and takes a forward current
  below 25 mA (p. 46, p. 124). From 5 V it draws about 23–25 mA, above the AXBB-E's 20 mA; about 100 Ω more per signal
  gives about 14–15 mA; or use a line driver *(inference: LED forward voltage 1.2–1.5 V assumed, not in the manual)*.
- **Wrong DIP setting:** 5 V into the 24 V setting is not received; 24 V into the 5 V setting burns the input resistor
  (p. 45).
- **Output count:** 12 step/dir signals for 6 axes, 8–9 TTL outputs: 4 axes on TTL; the other 2 on the Port#3 extension
  (12 non-isolated outputs, if the software allows step/dir there) or on the isolated outputs with the drive at 24 V
  (200 kpps; above 100 kHz a pull-up is needed: 2 kΩ / 1 W at the drive end or 500 Ω / 2 W at the controller output,
  p. 46).
- **I/O count:** 7 drives × (S-ON + ALM) against 6 isolated inputs and 7 isolated outputs (pins 2–8; the charge pump is
  O1): share S-ON, combine the alarms, or route them through the PLC.
- **Cable:** command cable shielded twisted pair, at most 3 m, shield to the controller's 0 V (p. 46). The AXBB-E 5 V
  ground is not isolated: bond the 5 V supply's 0 V to PE at one point.
- **Resolution:** at 400 kHz, 3000 rpm allows at most 8,000 pulses/rev and 2000 rpm 12,000; on the 24 V path
  (200 kpps) 4,000 and 6,000. Set with the drive's electronic gear. These are at rated speed: if the 3 kW Xinje motor
  is run towards its 6000 rpm maximum, 400 kHz allows only 4,000 pulses/rev.
