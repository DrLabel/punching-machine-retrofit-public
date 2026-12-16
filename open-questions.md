# Open questions for the vendor

To answer before buying anything. Record each answer with the date and who answered.

**Decided 2026-12-02:** questions are collected here and sent to the vendor only after the work is awarded.

1. **Software on the AXBB-E.** Does KaraCNC run with the CNCdrive AXBB-E instead of the parallel-port board? On which
   base software (UCCNC, Mach3 + UC plugin, Mach4)? Which licences are needed (UCCNC, Mach, KaraCNC) and are they
   included in the support price?
   - *Vendor statement (2026-12-09, reported by the user):* the vendor wants to install **Mach3**.
   - *Answer (WhatsApp 2026-12-01):* the software is Mach3, and the Mach3 licence is bought separately (not included
     in the support price). The vendor also wrote that the interface board will be replaced with the CNCdrive AXBB
     (link sent) and that the 25-pin parallel cable is not needed.
   - Our view: if KaraCNC is built on Mach3, keep Mach3. Mach4 is not a direct upgrade: it is a new program with its
     own screens, Lua scripting instead of Mach3's VB macros, its own profiles and its own plugin interface, so a
     Mach3-based KaraCNC (screens, tool-change and punch macros) would have to be rewritten *(inference, not checked
     against ArtSoft documentation)*. Mach3's parallel-port driver does not work on any 64-bit Windows; Windows 10 is
     listed for external motion devices (Mach3 page, https://www.machsupport.com/software/mach3/, read 2026-12-09).
     That limit does not apply here because motion goes through the AXBB-E over Ethernet *(inference)*. Mach3
     handles at most 6 axes (same page): enough for 6 axes on the AXBB-E plus the 7th on the PLC, with no margin.
   - Still open: Is KaraCNC built on Mach3 (screenset, macros, plugins)? Is there a Mach4 version of KaraCNC, and
     would the vendor support it at the same price? Which Mach3 version and which CNCdrive UCx00 plugin for the
     AXBB-E? Does Mach3 with that plugin drive all 6 axes, with step/dir for axes 5–6 on remapped pins (Port#3 or the
     isolated outputs, see question 16)? Are the Mach3 licence and the KaraCNC licence included in the
     support price?
   - Later move to Mach4 (only once the machine runs on Mach3): Which parts of KaraCNC are compiled plugins (DLLs)
     and which are screens, macros and Brains we can read? Do we receive the source of the macros, screens and any
     plugins? Does the KaraCNC licence allow us to modify it or port it to Mach4 ourselves, and would that end the
     vendor's support?
2. **Axis count.** The list has 7 servos; the AXBB-E controls at most 6 axes (manual §1).
   - *Answer (2026-12-01):* the 7th axis is handled by the PLC.
   - *Answer (WhatsApp 2026-12-01 and 2026-12-07):* it is a stand-alone axis, not synchronised with the others; its
     return to zero before a tool change can be programmed in the PLC and accessed through Mach3. The punching itself is run by
     the PLC and the axis movement by Mach3.
   - The 7th servo sets the **punch depth** (how far the punch enters the die; the user, 2026-12-14). The punch stroke
     is a flywheel mechanism with a clutch (WhatsApp 2026-12-07) and presumably stays mechanical *(inference)*.
   - Still open: which machine axis goes to each motor (X, Y, C1, C2, T1, T2, punch), and which one is on the PLC?
     Which PLC model, and does it have a high-speed pulse output (frequency?) for that drive? How does KaraCNC
     command that axis through the PLC, and how is it homed? Is the punch depth axis the one on the Fanuc Power Mate
     today, and which of the existing motors drives it?
3. **Drive interface.** How are the EL7-RS…PT drives wired to the AXBB-E: single-ended 5 V step/dir, or differential
   line drivers? Servo enable, alarm and alarm-reset signals — to the AXBB-E or to the PLC?
4. **PC / PLC I/O split.** Which signals go to the AXBB-E (6 isolated inputs, 7 isolated outputs plus the charge pump
   output, IDC26 extension) and which to the PLC? Are the 2 opto-isolator modules still needed with the AXBB-E? How
   do the PC and PLC talk (serial, Modbus, Ethernet, I/O lines)?
   - *Answer (WhatsApp 2026-12-01):* Modbus TCP or Modbus RS485 (the vendor has both PLCs; a USB to RS485 converter
     suits the PLC). Missing I/O is added through the PLC, which is included in the price.
   - *Answer (WhatsApp 2026-12-10):* the PLC has NPN inputs; PNP sensors need the PC817 modules in between.
5. **4-port network card.** What is each port for?
   - *Answer (WhatsApp 2026-11-30 and 2026-12-01):* works with USB, and an Ethernet card is also available; the motion
     control card needs its own network port; RJ45 for everything would be good.
   - Cables: 3 to 5 m is the normal length (vendor, 2026-12-01).
6. **PC.** Minimum specs for KaraCNC; does it run on Windows 10 IoT Enterprise LTSC 2021? Touchscreen or monitor +
   keyboard? Remote access tool for the online support?
   - *Answer (WhatsApp 2026-12-01):* any modern PC with Windows 10. Windows 11 tested on the bench only, not on a
     machine: stay on Windows 10.
7. **Motors and mechanics.** Do the 130 mm flange motors fit the existing mounts and couplings, or are adapter plates
   needed (who designs them)? Which axes need a brake? Absolute or incremental encoders, and how is homing done?
   - *Answers (WhatsApp 2026-12-01, 2026-12-07, 2026-12-10):* no axis needs a brake; incremental encoders. The user
     fits the new motors; the vendor can send mechanical drawings for adapters and fittings if needed. Homing: sensors
     on X and Y are easy; the auto-index (C) axes need extra sensors and sensor dogs, or each station is referenced
     once and Mach3 keeps it until a crash, power failure or operator mistake, corrected with the encoder index pulse (see [`sensors.md`](sensors.md#retrofit-notes)).
     Still open: where a C zero sensor can go on the die side (the user sees no place for one, 2026-12-07). The brake
     answer predates the identification of the 7th axis as punch depth: confirm it for that axis.
8. **Existing equipment.** What happens to the Fanuc 0-P, the Power Mate and the existing servo amplifiers and motors?
   Which existing sensors, limit switches, hydraulics/pneumatics and the tool turret mechanics are reused?
9. **Safety.** E-stop chain, safety relays, guards and light curtains; how the AXBB-E charge pump is used; CE
   compliance of the finished machine.
10. **Deliverables and terms.** Electrical drawings format; PLC program source; parameter backups; payment schedule;
    what is covered if the retrofit does not work; support period after commissioning.
    - *Vendor's process (WhatsApp 2026-12-10):* (1) he lists the electrical/electronic hardware to buy; we list the
      sensors, switches and pneumatic/hydraulic valves with their specs; he draws the wiring to the PLC and the
      motion interface; (2) we fit the new servo motors; (3) we wire the machine, the wiring is tested online as it
      progresses; (4) software install and configuration, all inputs and outputs tested, macros and brains programmed;
      (5) online test and fine tuning, operator training; CAM software on the design PC can be installed online too.
    - *Effort (WhatsApp 2026-11-30):* mechanical 20–30 h, electrical 50–70 h, then 10–15 h of online programming and
      setup; the last online stage is spread over 2–3 weeks. On site, the
      vendor's staff normally does it in 2–3 weeks.
    - *Availability:* the vendor is free from his current projects from **February** (WhatsApp 2026-12-10).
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
14. **PLC axis hand-off** (follows question 2). The PLC runs the punch (clutch) and the punch depth axis, the AXBB-E
    runs X, Y, C and T, so the "position, set depth, then punch" sequence is split between the two controllers, which
    affects timing and safety *(inference)*. How is the hand-off done, and what stops the punch if the PC or AXBB-E
    fails? The vendor says Mach3 is what limits speed, and that speeds close to today's are possible if the punch
    height is controlled well (WhatsApp 2026-12-07). Today's maximum is 480, or 310 in nibbling (user, same day; strokes
    per minute *(inference)*).
15. **Motor sizing against the original FANUC motors.** The machine has 5 × α6/2000 (1.0 kW, 6 N·m stall, 2000 rpm)
    and 2 × αL9/3000 (2.0 kW, 9 N·m stall, 3000 rpm), see [`servo-quotes.md`](servo-quotes.md#original-motors-fanuc-compared-with-the-proposals).
    The request asked 1.5 kW / 2500 rpm and 3 kW / 2000 rpm. Which axis is which, what speed and peak torque does each
    really need, and is 1.0 kW enough for the small axes? FANUC data (peak torque, inertia, flange, tapered Ø16 shaft) is
    now in the comparison, from the FANUC manual B-65142E/04. Do the new motors' spigot and bolt circle fit the existing
    mounts, and what couplings or pulleys replace the tapered shafts?
    - *Answer (WhatsApp 2026-12-02 and 2026-12-03):* for matching torque the vendor prefers 1500 or 2000 rpm motors to
      3000 rpm ones on the small axes, and 3 kW (or 2 kW) at 3000 rpm on the big ones. The existing timing pulleys are kept and re-bored from the
      tapered FANUC bore to the new straight shafts (user, on the wire EDM). See
      [`servo-quotes.md`](servo-quotes.md#vendors-view-on-sizing-whatsapp-2026-12-01-and-2026-12-02).
16. **Step/dir outputs for 6 axes on the AXBB-E** (Xinje DS5L2 drives, see [`axbb-e.md`](axbb-e.md#fit-with-the-xinje-ds5l2-drives)).
    6 axes need 12 step/dir signals; the AXBB-E has 8–9 TTL outputs (O9–O17), enough for 4 axes. Do the other 2 go on
    the Port#3 extension outputs (does the motion software, Mach3 with the UC plugin and KaraCNC, allow step/dir there? See question 1) or on the isolated outputs with the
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
20. **Questions asked on WhatsApp on 2026-11-30, not yet answered:** is the backlash of the C axes (play in the tool
    rotation) configurable? Can the existing physical buttons be kept (cycle start, stop, speed 25/50/75/100 %,
    X+/X−/Y+/Y− jog, tool unlock/change/load)? What is the hourly rate for troubleshooting after the work is finished?
    Will the machine keep at least all the functions it has today?
21. **Existing CNC programs.** The vendor uses CNCKAD with the Amada Aries post-processor and has a file converter in
    Mach3 from Amada codes (WhatsApp 2026-12-01). Keeping the machine's existing program files needs a converter written for them,
    charged separately, and the machine's user and programmer's manuals (the canned cycles are the complicated part:
    nibbling, punching arrays, punching on a line, a window, a circle with nibbling). Sample programs sent 2026-12-01. Do we keep the old programs, or move to the vendor's CAM?
    Which CAM licence, and at what cost?
    *Update 2026-12-14:* our JetCAM (v16.27) is licensed for the Tecnotransfer post only. The programs it writes use
    few codes (hits, `G70`, `G76` line punching, `M34`/`G75`/`M35` repositioning; nibbling with `M21`/`M22`
    *(inference: read from the post, no sample yet)*). `tools/tecno2amada/` converts each program JetCAM writes into
    Amada code through JetCAM's NC filter hook, so new programs need no separately charged converter for
    Tecnotransfer code; they still go through the vendor's Amada reader in Mach3. Still to do: nibbling (needs a test
    program), repositioning checked on the machine, and the header the vendor's reader expects (ask him for a CNCKAD
    Amada Aries sample file).
22. **Strip-miss / stuck-sheet sensor.** The machine has no sensor that stops it when the sheet stays stuck to the
    punch; the vendor can program it if we fit one (WhatsApp 2026-12-07). Which sensor, and where?
23. **Sheet repositioning** stays possible: standard programming with the vendor's controls (WhatsApp 2026-12-10).
