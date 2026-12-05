# Open questions for the vendor

To answer before buying anything. Record each answer with the date and who answered.

**Decided 2026-12-02:** questions are collected here and sent to the vendor only after the work is awarded.

1. **Software on the AXBB-E.** Does KaraCNC run with the CNCdrive AXBB-E instead of the parallel-port board? On which
   base software (UCCNC, Mach3 + UC plugin, Mach4)? Which licences are needed (UCCNC, Mach, KaraCNC) and are they
   included in the support price?
2. **Axis count.** The list has 7 servos; the AXBB-E controls at most 6 axes (manual §1).
   - *Answer (2026-12-01):* the 7th axis is handled by the PLC.
   - Still open: which machine axis goes to each motor (X, Y, C1, C2, T1, T2, punch), and which one is on the PLC?
     Which PLC model, and does it have a high-speed pulse output (frequency?) for that EL7 drive? How does KaraCNC
     command that axis through the PLC, and how is it homed?
3. **Drive interface.** How are the EL7-RS…PT drives wired to the AXBB-E: single-ended 5 V step/dir, or differential
   line drivers? Servo enable, alarm and alarm-reset signals — to the AXBB-E or to the PLC?
4. **PC / PLC I/O split.** Which signals go to the AXBB-E (6 isolated inputs, 7 isolated outputs plus the charge pump
   output, IDC26 extension) and which to the PLC? Are the 2 opto-isolator modules still needed with the AXBB-E? How
   do the PC and PLC talk (serial, Modbus, Ethernet, I/O lines)?
5. **4-port network card.** What is each port for?
6. **PC.** Minimum specs for KaraCNC; does it run on Windows 10 IoT Enterprise LTSC 2021? Touchscreen or monitor +
   keyboard? Remote access tool for the online support?
7. **Motors and mechanics.** Do the 130 mm flange motors fit the existing mounts and couplings, or are adapter plates
   needed (who designs them)? Which axes need a brake? Absolute or incremental encoders, and how is homing done?
8. **Existing equipment.** What happens to the Fanuc 0-P, the Power Mate and the existing servo amplifiers and motors?
   Which existing sensors, limit switches, hydraulics/pneumatics and the tool turret mechanics are reused?
9. **Safety.** E-stop chain, safety relays, guards and light curtains; how the AXBB-E charge pump is used; CE
   compliance of the finished machine.
10. **Deliverables and terms.** Electrical drawings format; PLC program source; parameter backups; payment schedule;
    what is covered if the retrofit does not work; support period after commissioning.
11. **Quotes.** *(Details not in the public copy.)*
12. **1.5 kW motor voltage.** The vendor list pairs the Leadshine ELM2M-1500LB130F-H motor (220 VAC) with the
    EL7-RS1500PT drive (400 VAC 3 ph). Which is intended: 220 V motors with EL7-RS1500P drives (and how are they fed
    from the 400 V network), or 400 V motors (which model, and does a 100 mm flange fit)? See
    [`servo-quotes.md`](servo-quotes.md#leadshine-voltage-mismatch).
13. **Step rate and resolution per axis.** The AXBB-E puts out at most 400 kHz (manual §1). At the vendor motors' rated
    speeds (2,500 rpm for 1.5 kW, 3,000 rpm for 3 kW, [`servo-quotes.md`](servo-quotes.md#leadshine-voltage-mismatch))
    that is at most 9,600 and 8,000 pulses per motor revolution *(inference)*. The drive's own pulse-input limit for
    the input type used may be lower (e.g. Delta ASDA-B3: 200 kpps open collector, i.e. 4,800 and 4,000 pulses/rev).
    For each axis: ballscrew pitch or gear ratio, the maximum speed needed, the electronic gear the vendor will set in
    the drive, and the resulting resolution in mm (or degrees) per pulse. Same question for the PLC axis.
14. **PLC axis hand-off** (follows question 2). If the punch stroke is the PLC axis, the "position, then punch"
    sequence is split between the AXBB-E and the PLC, which affects timing and safety *(inference)*. How is the
    hand-off between the two controllers done, and what stops the punch if the PC or AXBB-E fails?
15. **Motor sizing against the original FANUC motors.** The machine has 5 × α6/2000 (1.0 kW, 6 N·m stall, 2000 rpm)
    and 2 × αL9/3000 (2.0 kW, 9 N·m stall, 3000 rpm), see [`servo-quotes.md`](servo-quotes.md#original-motors-fanuc-compared-with-the-proposals).
    The request asked 1.5 kW / 2500 rpm and 3 kW / 2000 rpm. Which axis is which, what speed and peak torque does each
    really need, and is 1.0 kW enough for the small axes? FANUC data (peak torque, inertia, flange, tapered Ø16 shaft) is
    now in the comparison, from the FANUC manual B-65142E/04. Do the new motors' spigot and bolt circle fit the existing
    mounts, and what couplings or pulleys replace the tapered shafts?
16. **Step/dir outputs for 6 axes on the AXBB-E** (Xinje DS5L2 drives, see [`axbb-e.md`](axbb-e.md#fit-with-the-xinje-ds5l2-drives)).
    6 axes need 12 step/dir signals; the AXBB-E has 8–9 TTL outputs (O9–O17), enough for 4 axes. Do the other 2 go on
    the Port#3 extension outputs (does UCCNC/KaraCNC allow step/dir there?) or on the isolated outputs with the
    drives set to 24 V input (200 kpps; above 100 kHz a 2 kΩ / 1 W pull-up at the drive, DS5L2 manual p. 46)? Which axes go where?
17. **Servo-on, alarm reset and alarm signals for 7 drives.** Each DS5L2 has S-ON (SI1), ALM-RST (SI2) and ALM (SO2).
    The AXBB-E has 6 isolated inputs and 7 isolated outputs (pins 2–8; the charge pump is O1). Is one S-ON output shared by
    all drives and the alarms combined on one input, or do these signals go through the PLC?
18. **Pulse-input wiring to the DS5L2.** With DIP switches 1–2 ON (3.3–5 V input) each input draws about 23–25 mA
    through its 150 Ω resistor, above the AXBB-E's 20 mA per output. Series resistor (about 100 Ω) or a line driver?
    Command cables are limited to 3 m (shielded twisted pair): where do the drives sit relative to the AXBB-E? Where is
    the 5 V supply's 0 V bonded to PE?
19. **220 V drives (Xinje offer 302249).** The second Xinje offer uses 220 V class drives (DS5L2-21P0: 200–240 V,
    single- or three-phase; DS5K2-22P6: not in our documents), see [`servo-quotes.md`](servo-quotes.md#xinje-offer-302249). Does the machine's FANUC 400/200 V
    transformer exist and can it feed 7 drives, or should each drive run single-phase from 230 V phase-to-neutral, or
    is the 380 V offer (302247) preferred? Mains at 230 V may reach 253 V, above the drives' 240 V maximum, and 7
    single-phase drives load the phases unevenly *(inference)*. With 1.0 kW / 2500 rpm motors (≈ 3.8 N·m, against 6 N·m on the α6/2000)
    on the small axes and 2.6 kW / 2500 rpm on the big ones (the αL9 runs at 3000 rpm), is the torque and speed
    enough (see question 15)?
