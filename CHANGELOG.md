# Changelog

## 2026-12-15

- `bom.md`: motor couplings. A small axis uses a KTR ROTEX GS 24/28 jaw coupling (photos in `photos/`);
  each Xinje motor needs a new motor-side hub (5 × Ø22 priced, 2 × Ø28 to check on the big axes). README budget note.
  Motor lengths of FANUC and Xinje compared in the section text.

## 2026-12-14

- `servo-quotes.md`, README: status of the Delta and Leadshine requests from the owner's email on 2026-12-14. No quote
  yet. Leadshine passed the request to SIT Automation (Spain), whose contact is away until 2026-12-16. Delta has not
  answered and the 2026-12-01 request is not in the sent email; a request to Perfortronica (Delta supplier) is drafted,
  not sent.
- `tools/tecno2amada/`: converter from the JetCAM Tecnotransfer post (pp 42000) to Amada code, run by JetCAM's NC
  filter hook (`TEC2AMA.BAT`); writes to `\\Puncendora\CNC` and moves the original to `originais\`. Hits, `G70`,
  tool changes and `G76` line punching are converted; repositioning is refused until validated on the machine and
  nibbling until a sample program exists. Open question 21 updated.
- `bom.md`: drive protection for offer 302247 from the Xinje DS5L2 manual §1.5 (breakers Chint NXB-63 3P C10 × 5 and
  C16 × 2, semiconductor fuses FWP-10B/FWP-20B and their 14 × 51 mm equivalents, contactors and EMC filters per drive;
  fuse or breaker choice left to the electrician); USB to RS485 converter for the PLC added. README budget: Mach3
  licence added to the running total (bought separately, not part of the vendor support); costs not yet in any total listed.

- Vendor answers from the WhatsApp chat (2026-11-30 to 2026-12-10) recorded. `open-questions.md`: answers to 1
  (Mach3, licence bought separately), 2 (stand-alone PLC axis), 4 (Modbus TCP/RS485, NPN PLC inputs), 5, 6 (Windows 10),
  7 (no brakes, incremental encoders, homing options), 10 (vendor's process, effort, available from February), 15
  (1500 or 2000 rpm rather than 3000 rpm on the small axes, pulleys re-bored); 14 reworded; new 20–23 (unanswered questions of 2026-11-30, existing
  CNC programs and CAM, stuck-sheet sensor, sheet repositioning). `servo-quotes.md`: vendor's view on sizing, Xinje's
  covering email, brakes, Leadshine and Delta notes. `bom.md`: PC817 needed for PNP sensors, relay confirmed, Mach3
  licence not included, no brake supply. `sensors.md`: PLC is NPN, homing options.
- **7th axis corrected:** it sets the punch depth (how far the punch enters the die), not the punch stroke, which
  stays mechanical (flywheel and clutch) and is run by the PLC (`axbb-e.md`, `sensors.md`, `open-questions.md`,
  README).

- European Portuguese (PT-PT) version in `pt/`, mirroring every Markdown file except `AGENTS.md`, updated on
  request by an AI agent (no paid API, nothing automatic), through a PR on `docs/pt-pt-sync`.
  `tools/translate_pt.py` prepares the work, refuses translations that change numbers, code, links, private
  markers, headings, tables or money columns. The public copy includes `pt/`;
  `pt/<path>` is left out whenever `<path>` is, and Portuguese money headers are recognised
  (`tools/make_public.py`). README links the PT-PT version; `AGENTS.md` §6 added.

## 2026-12-12

- `README.md`: status updated (date, second Xinje offer 302249, sensor inventory from 2026-12-10 with the sensors
  still to trace, including the Y pre-slowdown switch); Files table names both Xinje offers; Mach3 licence line in
  the private budget reworded (the currency is the inference, not the amount).
- Public copy: the banner now lists `manuals/` among the folders left out (`tools/make_public.py`).

## 2026-12-10

- `sensors.md`: inventory of the machine's sensors and limit switches (31 devices) with model, Tecnology part code,
  contact, PMC input, what each checks and the related alarms and bypass bits. Sources: operator's manual chapters
  11–15 (added as `manuals/tecnotransfer-15sr-operator-manual-p109-128-sensors.pdf`) and the electrical drawings in
  `DrLabel/punching-machine` (sheets 42–52). All proximity sensors are 3-wire 24 V DC; PNP/NPN still to measure.
  Cam-reel sensors other than HDC, the moving-table dragger and off-cuts sensors not yet traced to an input.

## 2026-12-09

- `bom.md` and `README.md` switched from UCCNC to Mach3: Mach3 licence row (list price from the Mach3 shop, read
  2026-12-09; private), UCCNC kept only as the alternative. Status list notes the Mach3 decision.
- The vendor wants to install Mach3. Open question 1 updated: keep Mach3 if KaraCNC is built on it, since Mach4 is
  not a direct conversion *(inference)*; ask whether KaraCNC exists for Mach4, which AXBB-E plugin is used, and which
  licences are included. Sources: Mach3 page (64-bit parallel port, 6-axis limit) and AXBB-E product page, both read
  2026-12-09. Note in `axbb-e.md`; question 16 now refers to Mach3. Questions on a later port to Mach4 (compiled
  plugins, source code, licence terms).

## 2026-12-05

- Second Xinje servo offer, 302249 (dated 2026-12-03): PDF in `quotes/` (private), transcription and comparison with
  302247 and the FANUC motors in `servo-quotes.md`. 220 V class drives (DS5K2 on the big axes, DS5L2 on the small),
  MS6G-130 2500 rpm motors: 2.6 kW on the big axes, 1.0 kW on the small ones (≈ 3.8 N·m against 6 N·m on the
  original α6/2000, *inference*). Running budget note (private). Open question 19.

## 2026-12-02

- AXBB-E checked against the Xinje DS5L2 drives (`axbb-e.md`); open questions 16–18. Questions to the vendor are
  collected and sent only after the work is awarded.
- Support option chosen: online support, start to finish (vendor offer). Added to the running budget (private).
- FANUC manual B-65142E/04 added to `datasheets/`: max speed, rotor inertia, peak torque (from the curves), flange
  (□130, Ø110 spigot, 4 × Ø9 on Ø145), tapered Ø16 shafts and encoders of the original α6/2000 and αL9/3000 added to
  the comparison. Delta's small motor has less peak torque than the α6 (about −23 % at low speed, −7 % at
  2000 rpm).
- Running budget: Xinje servo offer 302247 added (private).
- Original FANUC motors read from the rating plates (5 × α6/2000, 2 × αL9/3000) and compared with the Leadshine,
  Xinje and Delta motors (power, speed, torque) in `servo-quotes.md`; plate photos in `photos/` (not public). The
  request had the speeds swapped against the originals. Open question 15 added.
- Xinje servo offer 302247 received: PDF in `quotes/` (private), transcription and check against the request in
  `servo-quotes.md`. Xinje DS5L2 drive manual, MS6S-130 catalogue and MS6 motor safety manual added to `datasheets/`.
- Relay blocks changed from Omron G6B-4BND DC24 (out of stock) to G6D-F4PU DC24 (3); running budget updated
  (private). Input polarity and contact rating still to confirm.

## 2026-12-01

- Review fixes: safety and power-distribution placeholders in the BOM; open questions 13 (step rate and resolution
  per axis) and 14 (which axis goes to the PLC); AXBB-E output count and IP addresses clarified; note on buying the
  Windows IoT licence. Public copy: AGENTS.md no longer published, empty "Public copy" heading and PR rule removed,
  banner says vendor documents are not included, build fails on links to excluded files, more currencies and
  unparsed tables.
- AXBB-E price from the CNCdrive webshop and 2 × PC817 8-channel opto-isolator modules from Amazon.es added to the
  BOM (prices private). Relay blocks G6B-4BND DC24 (3) and SSR G3NA-210B-UTU AC100-240 (2) chosen; running budget
  in the README (private).
- Repositories renamed: `puncenadora` → `punching-machine`, `puncenadora-retrofit` → `punching-machine-retrofit`,
  `puncenadora-retrofit-public` → `punching-machine-retrofit-public` (GitHub redirects the old names).
- Repository back to private; public copy without prices generated to `puncenadora-retrofit-public`
  (generated by a script on every push to `main`).
- Servo motor and drive quotes requested from Delta, Xinje and Leadshine: `servo-quotes.md` (request, status,
  Delta ASDA-B3 400 V candidates, Leadshine 220 V / 400 V mismatch). Open question 12 added.
- 7th axis will be handled by the PLC. Open question 2 updated.
- Repository created: vendor proposal (PDF + transcription), bill of materials with our changes (AXBB-E, Windows 10
  PC with 4-port NIC, no DB25 cable), PC requirements, AXBB-E notes from the manual, open questions for the vendor.
