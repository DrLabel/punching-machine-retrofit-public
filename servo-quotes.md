# Servo motor and drive quotes

*Updated 2026-12-14.* Quotes requested from **Delta**, **Xinje** and **Leadshine** for the 7 servo axes. Xinje has
answered twice ([offer 302247](#xinje-offer-302247), 380 V; [offer 302249](#xinje-offer-302249), 220 V, smaller
motors on the small axes). No other servo quote in the owner's email on 2026-12-14: Leadshine passed the request to
its Spanish distributor; Delta has not answered, and the 2026-12-01 request to Delta is not in the owner's sent email
(perhaps a web form or another account), so a request to a Delta supplier has been drafted (see the status table). Nothing bought.

## Request sent (2026-12-01)

Same requirement to the three manufacturers, based on the vendor list (see `vendor/proposal.md`).
Each one was asked to suggest suitable models and to quote with lead time.

| # | Item | Spec asked | Qty |
| --- | --- | --- | --- |
| 1 | Servo motor | 3.0 kW, 2000 rpm, no brake, keyed shaft, 130 mm frame | 2 |
| 2 | Servo drive | 3.0 kW, step/direction input, 400 V input | 2 |
| 3 | Servo motor | 1.5 kW, 2500 rpm, no brake, keyed shaft, 130 mm frame | 5 |
| 4 | Servo drive | 1.5 kW, step/direction input, 400 V input | 5 |
| 5 | Power + encoder cables/connectors | for the 7 sets; length to define | 7 sets |

The vendor's 3 kW Leadshine motor is 3000 rpm rated (9.8 N·m); the request said 2000 rpm. The original FANUC motors
are 3000 rpm on the big axes and 2000 rpm on the small ones ([below](#original-motors-fanuc-compared-with-the-proposals)).

Not stated in the request, to confirm with each answer:
- **Motor voltage must be 400 V**, to match the 400 V drives (see [Leadshine mismatch](#leadshine-voltage-mismatch)).
- **Encoder:** incremental is enough (homing at every start-up, no battery); absolute as an alternative.
- **Brake:** the request says no brake; the vendor list had a brake on the 3 kW motors. The vendor confirmed that
  none of the motors needs a brake (WhatsApp 2026-12-01); to confirm for the punch depth axis (open question 7).

## Original motors (FANUC) compared with the proposals

Read from the rating plates on the machine (photos 2026-12-02, `photos/fanuc-a6-2000-plate.png`
and `photos/fanuc-aL9-3000-plate.png`). The 5 small motors are α6/2000, the 2 big
ones αL9/3000.

| Plate field | Small axes (×5) | Big axes (×2) |
| --- | --- | --- |
| Model | GE Fanuc α6/2000 | GE Fanuc αL9/3000 |
| Motor spec | A06B-0127-B077#7000 | A06B-0564-B075#7000 |
| Serial / date | C97YC0078 / 97.11 | C981G0001 / 98.01 |
| Output (continuous) | 1.0 kW | 2.0 kW |
| Speed | 2000 rpm | 3000 rpm |
| Stall torque | 6 N·m (5.6 A) | 9 N·m (17 A) |
| Voltage / current | 140 V, 4.6 A | 114 V, 12 A |
| Frequency | 133 Hz | 200 Hz |
| Supply | 200 V inverter, 3 phase, Y | 200 V inverter, 3 phase, Y |
| Insulation / field | F, permanent magnet | F, permanent magnet |

How to read the comparison:
- FANUC gives **stall torque** (continuous, at standstill); the others give **rated torque** at rated speed. Modern
  servo catalogues have stall ≈ rated torque, so the two are compared directly *(inference)*.
- **P / ω at rated speed** is computed from rated power and speed for every motor, to compare like with like (the makers' own rated torque is in the row above): α6/2000 = 1000 W / 209.4 rad/s
  = 4.8 N·m; αL9/3000 = 2000 W / 314.2 rad/s = 6.4 N·m.
- Differences are against the FANUC motor of the same axis. αL = FANUC low-inertia series.
- Data not on the plates (max speed, rotor inertia, peak torque, flange, shaft, encoder) comes from the FANUC manual
  B-65142E/04 (GE Fanuc edition GFZ-65142E/04), *AC Servo Motor α series Descriptions*, February 2001
  (`datasheets/fanuc-B-65142E-04-alpha-servo-motor-descriptions.pdf`,
  from <https://s3.amazonaws.com/Icarus/DOCUMENTS/Fanuc_Manuals_1113.pdf>, downloaded 2026-12-02). Printed pages:
  α6/2000 data sheet p. 116, outline p. 132 (Fig. 3.3 (d)), code p. 106; αL9/3000 data sheet p. 189, outline p. 194
  (Fig. 3.3 (a)), code p. 184. Peak torque is read off the intermittent-operation line of the speed–torque curve
  (no number printed), so it is approximate.
- Add one column per new proposal.

### Small axes (×5)

|  | FANUC α6/2000 (original) | Leadshine ELM2M-1500LB130F-H (vendor list) | Xinje MS6G-130CN20B2-41P5 (offer 302247) | Delta ECM-B3M-K21315RS1 (candidate) | Xinje MS6G-130CN25B2-21P0 (offer 302249) |
| --- | --- | --- | --- | --- | --- |
| Rated power | 1.0 kW | 1.5 kW (**+50 %**) | 1.5 kW (**+50 %**) | 1.5 kW (**+50 %**) | 1.0 kW (same) |
| Rated speed | 2000 rpm | 2500 rpm (**+25 %**) | 2000 rpm (same) | 2000 rpm (same) | 2500 rpm (**+25 %**) |
| Max speed | 2000 rpm (Nmax, p. 116; higher with FANUC HRV control) | not recorded | not in the documents | 3000 rpm | not in the documents |
| Continuous torque | 6 N·m (stall) | 6 N·m (same) | ≈ 7.2 N·m *(inference)* (≈ **+19 %**) | 7.16 N·m (**+19 %**) | ≈ 3.8 N·m *(inference)* (≈ **−36 %**) |
| P / ω at rated speed (computed) | 4.8 N·m | 5.7 N·m (**+20 %**) | 7.2 N·m (**+50 %**) | 7.2 N·m (**+50 %**) | 3.8 N·m (**−20 %**) |
| Peak torque | ≈ 28 N·m up to ~1500 rpm, ≈ 23 N·m at 2000 rpm (curve, p. 116) | not recorded | not in the documents | 21.48 N·m (≈ −23 % at low speed, ≈ −7 % at 2000 rpm) | not in the documents |
| Rotor inertia | 0.0026 kg·m² (p. 116) | not recorded | not in the documents | not recorded | not in the documents |
| Motor voltage | 200 V class | **220 V** (drive is 400 V, see [mismatch](#leadshine-voltage-mismatch)) | 380 V class | 400 V | **220 V class** (drive DS5L2-21P0: 200–240 V, 1 or 3 phase) |
| Flange | □130 mm, spigot Ø110 0/−0.035, 4 × Ø9 on Ø145 (p. 132) | 130 mm | 130 mm | 130 mm | □130 mm, spigot Ø110h7, 4 × Ø9 on Ø145 (DS5L2 manual p. 36): same as the FANUC |
| Shaft | Ø16 taper 1:10, M10 × 1.25, key 5 mm (p. 132) | not recorded | keyed (B) | keyed (R) | **Ø22h6**, keyed (B) (p. 36) |
| Encoder | αI64 incremental (B0**77**, p. 106) | not recorded | 19-bit magnetic | 24-bit incremental (2) | 19-bit magnetic |
| Mass | 13 kg (p. 116) | not recorded | not in the documents | not recorded | not in the documents |

### Big axes (×2)

|  | FANUC αL9/3000 (original) | Leadshine ELM2L-3000LA130ET-H (vendor list) | Xinje MS6S-130CN30B2-43P0 (offer 302247) | Delta ECM-B3M-K21320RS1 (candidate 1) | Delta ECM-B3M-L21830RS1 (candidate 2) | Xinje MS6G-130CN25B2-22P6 (offer 302249) |
| --- | --- | --- | --- | --- | --- | --- |
| Rated power | 2.0 kW | 3.0 kW (**+50 %**) | 3.0 kW (**+50 %**) | 2.0 kW (same) | 3.0 kW (**+50 %**) | 2.6 kW (**+30 %**) |
| Rated speed | 3000 rpm | 3000 rpm (same) | 3000 rpm (same) | 2000 rpm (**−33 %**) | 1500 rpm (**−50 %**) | 2500 rpm (**−17 %**) |
| Max speed | 3000 rpm (Nmax, p. 189; higher with FANUC HRV control) | not recorded | 6000 rpm | 3000 rpm | 3000 rpm | not in the documents |
| Continuous torque | 9 N·m (stall) | 9.8 N·m (**+9 %**) | 9.8 N·m (**+9 %**) | 9.55 N·m (**+6 %**) | 19.1 N·m (**+112 %**) | ≈ 9.9 N·m *(inference)* (≈ **+10 %**) |
| P / ω at rated speed (computed) | 6.4 N·m | 9.5 N·m (**+50 %**) | 9.5 N·m (**+50 %**) | 9.55 N·m at 2000 rpm; above 2000 rpm less *(inference)* | 19.1 N·m at 1500 rpm | 9.9 N·m (**+56 %**) |
| Peak torque | ≈ 28 N·m up to 2000 rpm, ≈ 20 N·m at 3000 rpm (curve, p. 189) | not recorded | 29.4 N·m (≈ +5 %) | 28.65 N·m (≈ +2 %) | 57.29 N·m (≈ +105 %) | not in the documents |
| Motor voltage | 200 V class | 400 V | 380 V class | 400 V | 400 V | **220 V class** (drive DS5K2-22P6, not in our documents) |
| Flange | □130 mm, spigot Ø110 0/−0.035, 4 × Ø9 on Ø145 (p. 194) | 130 mm | 130 mm | 130 mm | **180 mm** | 130 mm (outline of the 2.6 kW model not in the DS5L2 manual) |
| Shaft | Ø16 taper 1:10, M10 × 1.25, key 5 mm (p. 194) | not recorded | keyed (B) | keyed (R) | keyed (R) | keyed (B); diameter not in the documents |
| Encoder | αA64 absolute (B0**75**, p. 184) | not recorded | 19-bit magnetic | 24-bit incremental (2) | 24-bit incremental (2) | 19-bit magnetic |
| Mass | 17 kg (p. 189) | not recorded | not in the documents | not recorded | not recorded | not in the documents |
| Inertia class / rotor inertia | low (αL), 0.00098 kg·m² (p. 189) | not recorded | low (MS6S) | not recorded | not recorded | medium (MS6G); value not in the documents |

### Vendor's view on sizing (WhatsApp 2026-12-01 and 2026-12-02)

- Aim: matching torque on the replacement motors. The FANUC motors have unusually high torque for their power: a
  1.5 kW 3000 rpm motor gives about 4.8 N·m against the FANUC 6 N·m, while a Xinje 1 kW 1500 rpm motor has similar
  torque, so on the small axes 1500 rpm motors are better than 3000 rpm ones. 2000 rpm is fine too (so the offered
  MS6G 2000 rpm motor suits him), and 2 kW motors at 2000 rpm would do for X and Y.
- Big axes: 3 kW at 3000 rpm is better; 2 kW motors at 3000 rpm would also work. Check whether 130 mm or 180 mm frames
  fit the machine.
- Encoders: incremental. No motor needs a brake (the punch depth axis still to confirm).
- Brands: Xinje as good as Delta (the vendor has used DS5L drives); Leadshine not used by him, but clients in India and
  the Dominican Republic use it; other brands are fine.
- FANUC timing pulleys have tapered bores: re-machine them to straight bores for the new motor shafts (2026-12-03;
  the user will do it on the wire EDM). See open question 15.

Findings:
- **Offer 302249 (220 V)** puts 1.0 kW motors on the small axes: same power as the α6/2000, but ≈ 3.8 N·m against
  6 N·m *(inference)*, the only proposal with less continuous torque than the original. Its big-axis motor is 2500 rpm
  rated, below the αL9's 3000 rpm. Details [below](#xinje-offer-302249).
- **The request had the speeds wrong.** The big axes run at 3000 rpm today, not 2000 rpm; the small axes at 2000 rpm,
  not 2500 rpm. Leadshine and Xinje match 3000 rpm on the big axes; the Delta B3 400 V motor codes are only K = 2000 rpm and L = 1500 rpm
  (catalogue p. 37), so candidate 1 reaches 3000 rpm only as max speed, with less torque *(inference)*.
- Every proposal has **as much or more continuous torque** than the original on both axes, except the Leadshine
  1.5 kW, which is equal (6 N·m).
- The 1.5 kW motors are 50 % more power than the 1.0 kW originals; a 400 V motor of about 1.0–1.3 kW at 2000 rpm
  (1.0 kW gives 4.8 N·m at rated speed, as the original; 6 N·m continuous at 2000 rpm needs about 1.26 kW) could be enough for the small axes *(inference: ask each maker; the vendor sized them)*.
- **Peak torque** decides the acceleration. Big axes: Xinje (29.4) and Delta K21320 (28.65) are about the same as the
  αL9 (≈ 28 N·m). Small axes: the Delta K21315 (21.48 N·m) has less peak torque than the α6/2000: about a quarter
  less at low speed (≈ 28 N·m up to ~1500 rpm), about 7 % less at 2000 rpm (≈ 23 N·m). The Xinje MS6G figure is still
  missing (ask Xinje).
- **Flange:** both FANUC motors are □130 mm with a Ø110 spigot and 4 × Ø9 holes on a Ø145 circle. The proposals are
  130 mm frames, but their spigot and bolt circle are not recorded here: check them against the machine's motor
  mounts before ordering *(inference: 130 mm servo frames commonly use Ø110 / Ø145, but this must be confirmed)*.
- **Shaft:** the FANUC shafts are Ø16 mm **tapered** (1:10) with an M10 nut; all proposals have straight keyed shafts.
  The couplings or pulleys on the machine will need to change *(inference)*.
- **Encoder:** the small α6 motors have incremental encoders (αI64), the big αL9 absolute ones (αA64).
- The α6/2000 has a heavy rotor (0.0026 kg·m², 2.7 × the αL9). A lower-inertia replacement changes the load-to-rotor
  inertia ratio; the drive tuning must account for it *(inference)*.

## Status

| Manufacturer | Requested | Answer | Models proposed | Lead time |
| --- | --- | --- | --- | --- |
| Delta | 2026-12-01 (text drafted by the retrofit vendor; not in the owner's sent email). New request to Perfortronica (Ílhavo), the Delta supplier the vendor suggested, drafted 2026-12-14 with photos of the FANUC nameplates, not yet sent | no answer | — | — |
| Xinje | 2026-12-01 | offer 302247, 2026-12-02 ([below](#xinje-offer-302247)) | DS5L2 drives, MS6S-130 (3 kW) and MS6G-130 (1.5 kW) motors, 5 m cables | 2 weeks |
| Xinje | not requested; sent by Xinje | offer 302249, dated 2026-12-03 ([below](#xinje-offer-302249)) | 220 V class: DS5K2 (2.6 kW) and DS5L2 (1.0 kW) drives, MS6G-130 2500 rpm motors, 5 m cables | 2 weeks |
| Leadshine | 2026-12-01 (web form, 2026-12-02 China time); FANUC nameplate photos sent to Leadshine and SIT Automation 2026-12-11 | forwarded by Leadshine (China) to its distributor SIT Automation (Spain) on 2026-12-02 and again on 2026-12-14; distributor's contact away until 2026-12-16; no quote yet | — | — |

## Xinje offer 302247

Received 2026-12-02 from Xinje Electronic GmbH (Andernach, Germany): `quotes/xinje-offer-302247.pdf`,
1 page, kept unmodified. Transcribed below as written (descriptions in the order printed; the PDF writes "Suitable DriverDS5L2…" without a
space).

| # | Qty | Description as written |
| --- | --- | --- |
| 1 | 2 | DS5L2-43P0-PTA |
| 2 | 2 | MS6S-130CN30B2-43P0; "Suitable Driver DS5L2/C2/K2-43P0-PTA/FS/FH"; DM6C-43P0-M |
| 3 | 2 | CP-SCT-B-05, CM-XL20T-05; "DS5L2/C2/K2-43P0-PTA/FS/FH MS6S-130 flange"; CNL/TH B2 |
| 4 | 5 | DS5L2-41P5-PTA |
| 5 | 5 | MS6G-130CN20B2-41P5; "Suitable Driver DS5L2/C2/K2-41P5-PTA/FH/FS" |
| 6 | 5 sets | CP-SCT-B-05, CM-L15T-05; DS5L2/C2/K2-20P7-PTA/FH/FS; DS5P/L1/L2/C1/C2/K2-21P0/21P5/22P3/22P6-PTA/FH/FS; DS5C1/C2/L1/L2/P/K2-41P0/41P5/42P3/43P0-PTA/FH/FS; "for MS6L-100, MS6G-110, MS6G-130 flange"; CN/CM/TL/TH B2 E2 |

Terms as written: "EXW Price" (ex works; the seller is in Andernach), delivery time 2 weeks, payment in advance (T/T).
No validity period is stated.

### Checked against the request and the Xinje manuals

Sources:
- DS5L2 user manual, SC5 14 20251230 v1.2.1 (`datasheets/xinje-DS5L2-user-manual.pdf`,
  from <https://cdn-en.xinje.com/2026/Updated%20manual/>, downloaded 2026-12-02). Page numbers are the printed ones.
- MS6S-130 catalogue, Chinese, printed September 2024 (`datasheets/xinje-MS6S-130-catalog-ZH.pdf`,
  from cdn.xinje.com, downloaded 2026-12-02). No printed page numbers: p. 1 = model table, p. 2 = naming rule.
- MS6 motor safety manual, MSC 01 20250617 (`datasheets/xinje-MS6-motor-safety-manual.pdf`,
  from <https://cdn-en.xinje.com/2026/>, downloaded 2026-12-02): installation, cabling and brake requirements; for
  reference, no figure below comes from it.

Motor code, per the naming rule (manual §1.2.1 p. 5; catalogue p. 2): MS6**S** low inertia / MS6**G** medium inertia;
130 = flange; **CN** = 19-bit magnetic encoder, single/multi-turn; **30 / 20** = rated speed 3000 / 2000 rpm;
**B** = shaft with key, oil seal and threaded hole; no **Z** = no brake; **2** = plug type B2; **4**3P0 / **4**1P5 =
380 V class, 3.0 / 1.5 kW. Cables (manual §1.3.1 p. 8): **CP-…** = encoder cable, **-B-** = with battery box;
**CM-…** = power cable without brake (CMB = with brake), XL = 4 × 2.0 mm², L = 4 × 1.5 mm²; **-05** = 5 m.

| Point | Finding |
| --- | --- |
| Quantities | 2 × (3 kW drive + motor + cable set), 5 × (1.5 kW drive + motor + cable set): matches the request. |
| 3 kW motor MS6S-130CN30B2-43P0 | Catalogue p. 1: 3.0 kW, 380 V, 130 mm, **3000 rpm rated** (6000 max), 9.8 N·m rated, 29.4 N·m peak, 19-bit encoder; paired with DS5L2/C2/K2-43P0-PTA. Same rated torque as the vendor's Leadshine 3 kW motor (9.8 N·m). The request asked for 2000 rpm (see the note at the top). |
| 1.5 kW motor MS6G-130CN20B2-41P5 | By the naming rule: 380 V, 1.5 kW, 130 mm, **2000 rpm rated** (the request asked 2500 rpm), medium inertia. Rated and peak torque are not in the downloaded documents: ask Xinje for the MS6G-130 400 V datasheet (the MS6G-130 catalogue on cdn-en.xinje.com returned 404 on 2026-12-02). At 1.5 kW and 2000 rpm the rated torque would be about 7.2 N·m *(inference: P = T·ω)*, more than the 6 N·m of the vendor's Leadshine motor. |
| Brake | Neither motor code has Z, and both power cables are CM, not CMB: **no brake** on any motor, as asked (naming rule p. 5; cables p. 8). The vendor list had a brake on the 3 kW motors; the vendor said none is needed (WhatsApp 2026-12-01); to confirm for the punch depth axis (open question 7). |
| Shaft | B = key, oil seal and threaded hole: keyed shaft, as asked. |
| Motor voltage | Class 4 = 380 V for both motors and drives (p. 5). No 220 V / 400 V mismatch as in the Leadshine list. |
| **Encoder** | CN = 19-bit magnetic encoder, single/multi-turn (p. 5). The offered encoder cable is **CP-SCT-B, "with battery box"** (p. 8): that is the multi-turn absolute setup, which needs a 3.6 V battery box replaced about every 2 years (p. 10, §5.7.2). The request said incremental is enough, no battery. Ask Xinje for the cable without battery box; without the battery, the drive can treat the encoder as single-turn (parameter P0-79 = 1, §5.7.1) and the axes home at every start-up *(to confirm with Xinje and the vendor)*. |
| "DM6C-43P0-M" (item 2) | DM6C is a separate Xinje servo drive series (user manual at <https://cdn-en.xinje.com/2026/>, read 2026-12-02). Probably listed as another compatible drive for the motor, not as an extra part *(inference)*; it has no price of its own. Confirm. |
| Pulse input (DS5L2) | Pulse + direction, chosen with DIP switches 1 and 2: OFF (default) = 24 V open collector, max **200 kpps** ("low-speed pulse"); ON = 3.3–5 V differential, max **500 kpps** (§3.2.1 p. 45; p. 46; table p. 124). 5 V into the 24 V setting is not received; 24 V into the 5 V setting burns the input resistor (p. 45). Input turns on at 10 mA, forward current < 25 mA (p. 46, p. 124). Command cable: twisted-pair shielded, **no longer than 3 m**, shield to the controller's 0 V, controller properly grounded; above 100 kHz from an open-collector output a pull-up resistor is needed (p. 46). |
| AXBB-E fit | AXBB-E step/dir outputs: 5 V TTL push/pull, 20 mA, up to 400 kHz, referenced to its 5 V ground ([`axbb-e.md`](axbb-e.md); AXBB-E manual §9.2 picture 2, p. 23). With the DS5L2 switches ON, output → P+5V / D+5V and AXBB-E 5V0 → P− / D− should work up to 400 kHz, inside the 500 kpps limit *(inference)*. Points to settle: (1) the DS5L2 input has a 150 Ω series resistor (p. 46), so one input may draw about (5 − 1.2…1.5 V) / 150 Ω ≈ 23–25 mA, above the AXBB-E's 20 mA per output; an extra ~100 Ω per signal gives about 14 mA, still above the 10 mA turn-on *(inference: LED forward voltage not given)*, or use a line driver. (2) Up to 6 axes on the AXBB-E need 12 step/dir signals but only 8–9 TTL outputs exist (O9–O17); axes on the isolated open-drain outputs would need the 24 V setting (200 kpps) and the pull-up above 100 kHz. Same for the PLC axis. (3) The shield goes to the AXBB-E 5V0, which is not isolated, so the 5 V supply's 0 V should be bonded to PE at one point *(inference)*. |
| Protection parts per drive (1.5 kW / 3 kW) | Fuse Bussmann FWP-10B / FWP-20B (§1.5.1 p. 15); breaker Chint NXB-63 3P C10 / C16 (§1.5.2 p. 16); contactor LC1 D09 / "LC1 D018" as printed, i.e. LC1D18 (§1.5.3 p. 16); EMC filter Schaffner FN3287-10-44-C28-R65 / FN3287-16-44-C33-R65, alternative FT430-10 / FT430-20 (§1.5.4 p. 17). For the safety and power section of [`bom.md`](bom.md). |
| Cables | 5 m each (p. 8); Xinje's standard lengths are 3, 5, 8, 10, 12, 16 and 20 m (p. 8). Measure the real runs before ordering. All offered cables are the normal type, not the high-flex T variant: if a run goes through a drag chain, ask for T *(inference)*. |
| Validity | The offer states no validity period. Ask Xinje. |

## Xinje offer 302249

Received 2026-12-05 (dated 2026-12-03) from Xinje Electronic GmbH, Andernach: `quotes/xinje-offer-302249.pdf`,
1 page, kept unmodified. It does not say whether it replaces 302247. Transcribed below as written.

| # | Qty | Description as written |
| --- | --- | --- |
| 1 | 2 | DS5K2-22P6-PTA |
| 2 | 2 | MS6G-130CN25B2-22P6; "Suitable Driver DS5LC2/K2-22P6-PTA/FS/FH" |
| 3 | 2 sets | CP-SCT-B-05, CM-L15T-05; DS5L2/C2/K2-20P7-PTA/FH/FS; DS5P/L1/L2/C1/C2/K2-21P0/21P5/22P3/22P6-PTA/FH/FS; DS5C1/C2/L1/L2/P/K2-41P0/41P5/42P3/43P0-PTA/FH/FS; "for MS6L-100, MS6G-110, MS6G-130 flange"; CN/CM/TL/TH B2 E2 |
| 4 | 5 | DS5L2-21P0-PTA |
| 5 | 5 | MS6G-130CN25B2-21P0; "Suitable driver DS5L2/K2/C2- 21P0-PTA" |
| 6 | 5 sets | CP-SCT-B-05, CM-L15T-05; *(compatibility text identical to item 3)* |

Terms as written: "EXW Price", delivery time 2 weeks, payment in advance (T/T), no validity period. The same
"tax-free intra-community delivery" note as 302247.

### What changed from offer 302247

|  | Offer 302247 | Offer 302249 |
| --- | --- | --- |
| Voltage class | 380 V (drives 380–440 V, three-phase) | **220 V** (DS5L2-21P0: 200–240 V, single- or three-phase, p. 2, p. 4; DS5K2-22P6: not in our documents) |
| Big axes (×2) | DS5L2-43P0 + MS6S-130CN30B2-43P0: 3.0 kW, 3000 rpm, low inertia | **DS5K2**-22P6 + MS6G-130CN25B2-22P6: 2.6 kW, 2500 rpm, medium inertia |
| Small axes (×5) | DS5L2-41P5 + MS6G-130CN20B2-41P5: 1.5 kW, 2000 rpm | DS5L2-21P0 + MS6G-130CN25B2-21P0: **1.0 kW**, 2500 rpm |
| Cables | 5 m; CM-XL20T (4 × 2.0 mm²) on the big axes | 5 m; CM-L15T (4 × 1.5 mm²) on all 7 axes |
| Brake | none | none (no Z in the motor codes, CM cables) |
| Encoder cable | CP-SCT-B, with battery box | same |
| Lead time, terms | 2 weeks, EXW, payment in advance | same |


### Checked against the FANUC motors and the Xinje manual

Source: DS5L2 user manual (same file as above); printed pages. The MS6G-130 catalogue on cdn-en.xinje.com still
returns no PDF (2026-12-05), so rated and peak torque of both motors are not in our documents; the torques below are
P / ω *(inference)*.

| Point | Finding |
| --- | --- |
| Motor codes | Naming rule (manual §1.2.1 p. 5): MS6**G** medium inertia; **CN** 19-bit magnetic encoder; **25** = 2500 rpm rated; **B** keyed shaft; no Z = no brake; **2**1P0 / **2**2P6 = **220 V class**, 1.0 / 2.6 kW. |
| **Small axes: torque** | 1.0 kW at 2500 rpm ≈ **3.8 N·m** rated *(inference)*, against **6 N·m** stall of the FANUC α6/2000 (−36 %) and ≈ 7.2 N·m of the 1.5 kW motor in 302247. Same power as the original, but the speed is higher and the torque lower. If the axes need the original torque at low speed, this motor is too small. Peak torque (≈ 28 N·m on the α6 up to ~1500 rpm) is not known for the MS6G: ask Xinje. |
| Big axes: torque and speed | 2.6 kW at 2500 rpm ≈ **9.9 N·m** rated *(inference)*, against 9 N·m stall of the αL9/3000 (+10 %). But the αL9 runs at **3000 rpm** rated; this motor is 2500 rpm rated, and its max speed is not in our documents. Ask Xinje for the max speed and the torque at 3000 rpm. 302247's MS6S-130 did 3000 rpm rated, 6000 max, 29.4 N·m peak. Medium inertia instead of the αL9's low inertia. |
| **Supply voltage** | DS5L2-2□P□ drives take single- or three-phase AC 200–240 V (p. 2; table p. 4). The machine has 400 V three-phase. Options: each drive single-phase from 230 V phase-to-neutral (the manual says to use L1 and L3 for single phase, p. 42), spread over the three phases; or a three-phase transformer. Caveats *(inference, for the electrician and Xinje)*: 230 V mains may reach 253 V (+10 %), above the drive's 240 V maximum, so a 400/220 V or 400/200 V secondary leaves more margin than 400/230 V; 7 single-phase drives split 3/2/2 are unbalanced and load the neutral; whether the DS5K2-22P6 accepts single phase is not in our documents. The FANUC drives are 200 V class too, so the machine may already have a 400/200 V transformer that could be reused *(inference: check on the machine)*. Single-phase input current: DS5L2-21P0 6 A (3PH 4.4 A); the DS5L2-22P6 takes 8 A (3PH 7.4 A) (p. 4), DS5K2-22P6 not in our documents. 400 V work is for a qualified electrician. |
| **DS5K2 drive on the big axes** | The big axes get a DS5**K2**, the small ones a DS5**L2**. The DS5K2 is not in our documents: its pulse input (levels, max frequency), wiring and parameters may differ from the DS5L2 checked against the AXBB-E in [`axbb-e.md`](axbb-e.md). Ask Xinje why K2 and not DS5L2-22P6 (in the DS5L2 manual, p. 4), and for the DS5K2 manual. Item 2's note says "DS5LC2", probably a typo for DS5L2/C2 *(inference)*. |
| Flange and shaft (1.0 kW) | □130, Ø110h7 spigot, 4 × Ø9 on Ø145 (p. 36): **the same mounting as both FANUC motors** (FANUC manual p. 132 / p. 194). Shaft **Ø22h6** straight with key, against the FANUC Ø16 taper 1:10: couplings or pulleys change *(inference)*. Motor length 119.5 mm without brake (p. 36). The 2.6 kW model's outline is not in the DS5L2 manual. |
| Power cable | CM-L15T, 4 × 1.5 mm², on all 7 axes, including the 2.6 kW motors (the text of items 3 and 6 lists K2-22P6 as compatible). DS5L2-22P6 continuous output is 10.5 A (p. 4) and the manual gives 1.5 mm² U/V/W wire for it and for the 21P0 (p. 39) *(the DS5K2 figure is not in our documents)*. |
| Encoder / battery | Same CP-SCT-B cable "with battery box" as 302247: same point as above (ask for the cable without battery box if homing at every start-up is fine). |
| Protection per 1.0 kW drive | Fuse FWP-20B (p. 15); breaker NXB-63 3P C20 (p. 16); contactor LC1D18 (p. 16, printed "LC1 D018"); EMC filter Schaffner FN3287-16-44-C33-R65, alternative FT430-20 (p. 17). These are three-phase parts (the breaker is 3P); p. 17 lists FT130 single-phase filters, so filter and breaker depend on single- or three-phase supply *(inference)*. Larger than for the 1.5 kW 380 V drive (FWP-10B, C10, LC1D09), because the current is higher at 220 V. |

Xinje's covering email to offer 302247 (forwarded in the WhatsApp chat, 2026-12-02): the 3.0 kW motors exist only at 1500
and 3000 rpm (3000 offered); the 1.5 kW motors with a 130 mm frame only at 1500 and 2000 rpm (2000 offered); a 1.5 kW
3000 rpm motor exists only with a 110 mm frame. Delivery 2–3 weeks (the PDF says 2), shipping from Germany not
included, about 3 working days in transit; Xinje also accepts the buyer's own forwarder. A later Xinje reply: all
models from 1.5 to 3.0 kW are only available at 1500 or 3000 rpm, so the offer cannot be changed. This conflicts with
the first email and with offer 302247, which has a 1.5 kW 2000 rpm MS6G-130: ask Xinje whether that motor is still
valid.

To ask Xinje (not the vendor): MS6G-130CN25 1.0 kW and 2.6 kW datasheets (rated and peak torque, max speed, rotor
inertia, 2.6 kW outline and shaft); DS5K2 manual and why K2; whether 302249 replaces 302247; validity; invoice
without VAT.

## Delta: catalogue candidates (for checking the answer)

Source: Delta ASDA-B3 catalogue, EN, 2024-07-03 (<https://servotech.dk/wp-content/uploads/DELTA_IA-ASDA_ASDA-B3_C_EN_20240703.pdf>,
read 2026-12-01). Printed page numbers: 400 V motor tables p. 48–49 (PDF pages 51–52), combination table p. 29,
motor code p. 37, drive code p. 31.

Motor code: ECM-B3M-**K** = 400 V / 2000 rpm, **L** = 400 V / 1500 rpm; encoder **2** = 24-bit incremental,
**A** = 24-bit absolute; **R** = keyway + oil seal, no brake (**S** = with brake); **S** = Mil-spec connector + standard
shaft diameter (100–220 mm frames); **1** = standard product. Drive ASD-B3-xx**43**-**L** = 400 V three-phase, pulse/direction (PT) + RS-485.
Delta notes that not all permutations exist, so each part number must be confirmed by Delta.

| Axis | Motor | Motor data | Drive |
| --- | --- | --- | --- |
| 1.5 kW (×5) | ECM-B3M-K21315RS1 | 130 mm, 1.5 kW, 7.16 N·m (peak 21.48), 2000 rpm (max 3000), 4.09 A | ASD-B3-1543-L |
| 3 kW (×2), option 1 | ECM-B3M-K21320RS1 | 130 mm, **2 kW**, 9.55 N·m (peak 28.65), 2000 rpm (max 3000), 5.3 A | ASD-B3-2043-L |
| 3 kW (×2), option 2 | ECM-B3M-L21830RS1 | **180 mm**, 3 kW, 19.1 N·m (peak 57.29), 1500 rpm (max 3000), 9.1 A | ASD-B3-3043-L |

Gaps against the request:
- **No 3 kW motor in 130 mm** in the B3 400 V range. Option 1 keeps the 130 mm flange with about the same rated torque
  as the Leadshine 3 kW motor (9.55 vs 9.8 N·m); option 2 is a true 3 kW but needs a 180 mm mount.
- **No 2500 rpm motor.** The 130 mm 1.5 kW motor is 2000 rpm rated, 3000 rpm max.
- Older ASDA-A2 alternative for 3 kW, 130 mm, 3000 rpm, 400 V: ECMA-J11330 + ASD-A2-3043-M *(unverified: not in
  the B3 catalogue, from distributor listings only; to ask Delta)*.

Pulse input (same catalogue, 400 V drive specifications p. 33): pulse + direction up to 4 Mpps differential (line
driver), 200 kpps open collector. The AXBB-E outputs are 5 V single-ended, up to 400 kHz ([`axbb-e.md`](axbb-e.md)).
The catalogue wiring page (p. 64) gives 2.8–3.6 V for the differential input ("Do not input 24V power") and 24 V
PULL HI for open collector, so 5 V single-ended fits neither as is *(inference: open collector at 200 kpps limits
6,000 pulses/rev to 2,000 rpm; for 3,000 rpm use fewer pulses/rev, e.g. 4,000, or a 5 V → differential line driver;
check the CN1 wiring in the ASDA-B3 manual)*.

Control supply: the 400 V drives need a separate single-phase 380–400 VAC control supply on L1C/L2C, not 230 V
(p. 33 and p. 64).

## Leadshine voltage mismatch

Found on the Leadshine product pages (read 2026-12-01) for the vendor list:

| Part | Leadshine page | Voltage |
| --- | --- | --- |
| Motor ELM2M-1500LB130F-H | <https://www.leadshine.com/product-detail/ELM2M-1500LB130F-H.html> | **220 VAC**; 6 N·m, 2500 rpm, 130 mm, no brake |
| Drive EL7-RS1500PT | <https://www.leadshine.com/product-detail/EL7-RS1500PT.html> | **400 VAC 3 ph**; 5.4 A |
| Motor ELM2L-3000LA130ET-H | <https://www.leadshine.com/product-detail/ELM2L-3000LA130ET-H.html> | 400 VAC; 9.8 N·m, 3000 rpm, 130 mm, with brake |
| Drive EL7-RS3000PT | <https://www.leadshine.com/product-detail/EL7-RS3000PT.html> | 400 VAC 3 ph; 11.9 A |

The 1.5 kW motor (220 V) does not match its drive (400 V). Leadshine lists the 400 V ELM2L-1500LA100ET-H next to the
EL7-RS1500PT (<https://www.leadshine.com/product-detail/servo-drive/servo/ELM2L-1500LA100ET-H%20MS10A.html>, read
2026-12-01), but that motor has a 100 mm flange and 4.9 N·m at 3000 rpm, less than the 6 N·m of the 130 mm 220 V
motor. Asked in open question 12; the vendor did not answer it directly and suggested other brands instead
(WhatsApp 2026-12-01). The user also noted that Leadshine is phasing out the EL7-RS line in favour of EL7-RSS (not
checked here), and that the listed Leadshine motors are end of life *(as reported in the chat, not checked)*.

Delta supplier in Portugal suggested by the vendor: Perfortronica (link sent in the chat 2026-12-01:
<https://www.perfortronica.pt/servo-drives-servo-motores/delta-servo-motor-a2-ecma>, an A2/ECMA page, not read here);
the vendor recommends the Delta **B3** series.

