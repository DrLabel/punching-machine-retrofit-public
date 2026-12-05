# Control PC

The vendor suggested a used Dell Optiplex 780.
We want something better, still on **Windows 10**, with a
**4-port network card**.

## Requirements

| Item | Requirement | Reason |
| --- | --- | --- |
| OS | Windows 10, 64-bit | AXBB-E supports Windows XP, 7, 8, 8.1 and 10 (manual §4); the vendor's software runs on Windows. |
| Windows edition | **Windows 10 IoT Enterprise LTSC 2021** recommended | Windows 10 Home/Pro stopped receiving security updates in October 2025; LTSC 2021 IoT is supported until January 2032 and has no feature updates that could break the CNC setup. Confirm with the vendor that KaraCNC runs on it. IoT Enterprise is normally sold preinstalled through OEM / embedded channels, not as a retail licence, so plan to buy it with the PC (e.g. an industrial PC) *(inference; check with the seller)*. |
| CPU | Intel Core i5, 6th–8th gen or newer | Plenty for a CNC HMI; cheap on the used market. |
| RAM | 8 GB or more |  |
| Storage | SSD, 240 GB or more | Faster boot, no moving parts in a dusty shop. |
| Expansion | Free **PCIe x4 or x16** slot for the 4-port NIC | Most 4-port cards (e.g. Intel I350-T4) are PCIe x4. In an SFF case the card needs a **low-profile bracket**. |
| Network | 4-port Gigabit NIC + onboard port | The AXBB-E manual prefers a network card on PCI/PCIe for the controller link (§4) and a fixed IP: 10.10.10.10/24 on the PC side (§5.1.1; that it is the PC address is an *(inference)*, see [`axbb-e.md`](axbb-e.md)). |
| Display | Output for the operator touchscreen/monitor | Size and type to confirm with the vendor. |

Examples (used, to be quoted): Dell OptiPlex 7050 / 7060 / 7070 (MT or SFF), HP EliteDesk 800 G3/G4,
Lenovo ThinkCentre M910/M920.

## Network plan (draft — to confirm with the vendor)

| Port | Use | IP |
| --- | --- | --- |
| Onboard | Shop LAN / internet for remote support | DHCP |
| NIC port 1 | AXBB-E, direct cable | static, 10.10.10.x/24 |
| NIC port 2–4 | To confirm (PLC? servo drive tuning? spare?) | — |

## Setup notes

- Disable power saving on the AXBB-E network port, automatic sleep and Windows Update restarts during work hours.
- Remote support needs a remote desktop tool agreed with the vendor; keep it off when not in use.
