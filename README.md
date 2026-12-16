# Puncenadora retrofit — Tecnotransfer 15 SR

> **Public copy.** Generated automatically from a private repository: prices, quotes and vendor documents are
> left out. Files under `vendor/`, `datasheets/`, `manuals/`, `quotes/` and `photos/` that the text refers to are not
> included. Pull requests are not accepted here.

Planning and documentation for a possible control retrofit of the Tecnotransfer 15 SR CNC punching machine
(1998, GE Fanuc Series 0-P), using a remote-retrofit vendor's **KaraCNC** PC-based controller.

The machine's history, original manuals, backups and the T-axis zero fault investigation live in
[DrLabel/punching-machine](https://github.com/DrLabel/punching-machine) (private). This repository covers only the
retrofit.

*Versão em português (PT-PT): [`pt/README.md`](pt/README.md), traduzida automaticamente a partir deste texto.*

## Status

*Updated 2026-12-14.* **Proposal under evaluation — nothing bought yet.**

- [x] Vendor hardware list received (`vendor/required_hardware.pdf`), transcribed in `vendor/proposal.md`.
- [x] Our changes to the list decided: CNCdrive **AXBB-E** instead of the Mach3 parallel-port board, better
      Windows 10 PC with a 4-port network card, no DB25 parallel cable. See [`bom.md`](bom.md).
- [ ] Motion software: the vendor wants **Mach3** (confirmed on WhatsApp 2026-12-01; licence bought separately),
      presumably through CNCdrive's UCx00 plugin for the AXBB-E (to confirm). Mach4 is not a direct conversion *(inference)*; a later move only once the machine runs (open
      question 1).
- [x] AXBB-E manual read: [`axbb-e.md`](axbb-e.md). It drives at most 6 axes; the plan has 7 servos.
- [x] 7th axis: handled by the PLC (decided 2026-12-01), stand-alone; it is the **punch depth** axis (user,
      2026-12-14). The punch stroke is a flywheel and clutch mechanism, handled through the PLC (vendor, 2026-12-07).
      The PLC pulse output still to confirm.
- [ ] Send [`open-questions.md`](open-questions.md) to the vendor **after the work is awarded** (decided 2026-12-02) and
      record the answers. Until then, new doubts are only added to the list.
- [x] Servo motor and drive quotes requested from Delta, Xinje and Leadshine (2026-12-01): [`servo-quotes.md`](servo-quotes.md).
- [ ] Receive and compare the servo quotes. Xinje offers [302247](servo-quotes.md#xinje-offer-302247) received
      2026-12-02 and [302249](servo-quotes.md#xinje-offer-302249) received 2026-12-05. Leadshine passed the request to its
      Spanish distributor (no quote yet); Delta has not answered, request to a Delta supplier drafted 2026-12-14.
- [ ] Get local quotes (AXBB-E, PC, NIC, electrical parts).
- [x] Support option chosen (2026-12-02): **online support, start to finish** (not the on-site visit).
- [x] Machine sensors and limit switches inventoried (2026-12-10): [`sensors.md`](sensors.md). PNP/NPN still to
      measure; the cam-reel sensors other than the top dead centre one, the moving-table dragger and off-cuts sensors
      and the Y pre-slowdown switch not yet traced to an input.
- [ ] Receive the vendor's electrical drawings and motor installation guidelines.
- [ ] Vendor free from his current projects from **February** (WhatsApp 2026-12-10). Answers given on WhatsApp
      (2026-11-30 to 2026-12-10) are recorded in [`open-questions.md`](open-questions.md).

## Vendor offer (summary)

| Option | Includes |
| --- | --- |
| Online support, start to finish | Preprogrammed PLC shipped by the vendor, software installation and configuration, operator training, electrical schematics, mechanical modification assistance, PLC programming and testing — all online |
| Personal visit | Same, on site |

**Chosen 2026-12-02: online support, start to finish.**

Servo motors, drives, PC, motion control card, interface boards etc. are bought **by us, locally**, following
the vendor's recommendations. The vendor provides electrical drawings and motor installation guidelines.

## Files

| Path | Content |
| --- | --- |
| [`bom.md`](bom.md) | Bill of materials: vendor list, our changes, status |
| [`pc-spec.md`](pc-spec.md) | Control PC requirements (Windows 10, 4-port NIC) |
| [`servo-quotes.md`](servo-quotes.md) | Servo quotes: request, status, Xinje offers 302247 and 302249 and their check, Delta catalogue candidates, Leadshine voltage mismatch |
| [`axbb-e.md`](axbb-e.md) | CNCdrive AXBB-E: facts from the manual and what they mean for this machine |
| [`open-questions.md`](open-questions.md) | Questions for the vendor before spending money |
| [`sensors.md`](sensors.md) | Machine sensors and limit switches: model, contact, PMC input, function (operator's manual + electrical drawings) |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed, by date |
| [`pt/`](pt/README.md) | European Portuguese (PT-PT) version of the Markdown, generated from the English; do not edit by hand |

