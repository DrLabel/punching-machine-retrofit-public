# Puncenadora retrofit — Tecnotransfer 15 SR

> **Public copy.** Generated automatically from a private repository: prices, quotes and vendor documents are
> left out. Files under `vendor/`, `datasheets/`, `quotes/` and `photos/` that the text refers to are not included. Pull
> requests are not accepted here.

Planning and documentation for a possible control retrofit of the Tecnotransfer 15 SR CNC punching machine
(1998, GE Fanuc Series 0-P), using a remote-retrofit vendor's **KaraCNC** PC-based controller.

The machine's history, original manuals, backups and the T-axis zero fault investigation live in
[DrLabel/punching-machine](https://github.com/DrLabel/punching-machine) (private). This repository covers only the
retrofit.

## Status

*Updated 2026-12-02.* **Proposal under evaluation — nothing bought yet.**

- [x] Vendor hardware list received (`vendor/required_hardware.pdf`), transcribed in `vendor/proposal.md`.
- [x] Our changes to the list decided: CNCdrive **AXBB-E** instead of the Mach3 parallel-port board, better
      Windows 10 PC with a 4-port network card, no DB25 parallel cable. See [`bom.md`](bom.md).
- [x] AXBB-E manual read: [`axbb-e.md`](axbb-e.md). It drives at most 6 axes; the plan has 7 servos.
- [x] 7th axis: handled by the PLC (decided 2026-12-01). Which axis, and the PLC pulse output, still to confirm.
- [ ] Send [`open-questions.md`](open-questions.md) to the vendor **after the work is awarded** (decided 2026-12-02) and
      record the answers. Until then, new doubts are only added to the list.
- [x] Servo motor and drive quotes requested from Delta, Xinje and Leadshine (2026-12-01): [`servo-quotes.md`](servo-quotes.md).
- [ ] Receive and compare the servo quotes. Xinje offer received 2026-12-02 ([`servo-quotes.md`](servo-quotes.md#xinje-offer-302247));
      Delta and Leadshine still waiting.
- [ ] Get local quotes (AXBB-E, PC, NIC, electrical parts).
- [x] Support option chosen (2026-12-02): **online support, start to finish** (not the on-site visit).
- [ ] Receive the vendor's electrical drawings and motor installation guidelines.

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
| [`servo-quotes.md`](servo-quotes.md) | Servo quotes: request, status, Xinje offer and check, Delta catalogue candidates, Leadshine voltage mismatch |
| [`axbb-e.md`](axbb-e.md) | CNCdrive AXBB-E: facts from the manual and what they mean for this machine |
| [`open-questions.md`](open-questions.md) | Questions for the vendor before spending money |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed, by date |

