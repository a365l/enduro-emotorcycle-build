# Fuse Selection - Raw Decision Notes (03/12/26)

_Raw notes captured at the time of the decision. To be written up properly as a trade study for the documentation pack later. Screenshots of the options are in `fuse-selection-evidence/`._

## Problem
The 72 V accessory circuits (key feed, DC-DC input, charger line) had no fuses, or used 32 V car blade fuses. Car blade fuses aren't rated to break a 72-84 V DC fault arc. The 12 V side (lights, horn, indicators) needs fusing too, after the DC-DC.

## Requirements
- DC voltage rating ≥ 84 V (pack at full charge), with margin
- Current rating sized to protect the wire, not just the load
- Fits on a bike: compact, secure, wireable with thin wire
- Cheap, available quickly in the UK

## Options considered
| Option | Rating | Notes | Decision |
|---|---|---|---|
| Car blade fuses (ATO/mini) | 32 V | Not DC-rated for 72 V faults | ❌ 72 V side. ✅ 12 V side only, + supervised bench tests as a stopgap |
| 58 V blade fuses | 58 V | Made for 48 V systems, below 84 V | ❌ |
| 5x20 ceramic | Usually 250 V **AC** only | DC rating often not stated | ❌ unless DC-rated |
| CPC 5x20 / blade inline holders | 32-50 V | Wrong voltage | ❌ |
| CPC Schurter DIN 10x38 holder (0091.0001) | 1000 V DC, 30 A | Correct, but £10.68 ex VAT each | ❌ cost |
| CPC Eaton Bussmann panel-mount 10x38 (BK1-HPS-611E) | 600 V, 30 A | Neat, ~£6.67 inc | Alternative |
| Amazon MC4 inline PV fuse holders | 1000 V DC | Need MC4 connectors / thick solar cable | ❌ awkward with thin wire |
| **Amazon DEWIN 10x38 DIN holders (4-pack)** | **1000 V DC, 32 A** | £10.49 + £4.49, screw terminals, blown-fuse indicator | ✅ chosen |
| **Heschen 10x38 gPV 3 A (10-pack)** | **1000 V DC** | £8.94 | ✅ key feed + DC-DC input |
| Heschen RT18-32 gG 10 A | **500 V AC** (gG) | Cheap (£5.99) but AC-only, no DC rating | ❌ rejected after reading the label |
| 10 A gPV 1000 V DC (Heschen ST-10PV / Wengart / CNLONQ) | 1000 V DC | £12-24 per 10-pack | Pending, for charger line |
| Bolatus 80 pc blade assortment | 32 V | £5.95 | ✅ 12 V side + bench-test stopgap |

## Decisions
- 72 V side: 10x38 **gPV, 1000 V DC** fuses in DIN-rail holders, mounted on a short 35 mm DIN rail in the battery box
  - Key feed: 3 A
  - DC-DC input: 3 A
  - Charger line: already has a yellow 20 A car blade fuse at the battery (photo 05, session 02). It works in normal use, but it's 32 V rated and may not break a 72 V DC fault. Low-priority upgrade to a 10 A gPV once the charger's output current is checked.
  - Main power: protected by the BMS for now. A DC-rated main fuse/breaker (~125-150 A, ≥100 V DC) is a later upgrade.
- 12 V side: standard blade fuses in a 6-way fuse box (light bar 7.5 A; headlight / indicators / horn 2-5 A)
- Holders as close to B+ as possible. Ferrules on wire ends in screw terminals. Wire everything dead (XT unplugged); fit the fuse last.

## Lesson
The label matters: "~" = AC, "⎓" / "DC" = DC. "gPV" = photovoltaic DC fuse. A cheap fuse with the right amps but the wrong voltage type was nearly bought.
