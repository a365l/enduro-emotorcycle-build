# Wire Joining - Raw Research Notes (28/12/26)

_Raw notes from the session, not a final decision. Follows on from `wiring-method.md`, where I went crimp-only from Phase 2. Specs were looked up with an AI assistant and come from the maker and seller pages listed under Sources. Nothing here has been tested by me yet._

## Problem
My crimps on thin wire keep coming out (FL-009). The red terminals are too big for the thinnest wires. Folding the wire double and squeezing as hard as I can breaks the plastic before the joint is strong. After redoing the fuse holder, I wondered if I could join every wire with a small connector that has a clamp like that on each side.

## Requirements
- Grips thin signal wire as well as normal wire
- Rated above my full charge voltage (~84 V)
- Holds up to vibration
- Can be done in a tight space and undone again
- Cheap

## Options considered
| Option | For | Against | Status |
|---|---|---|---|
| Red butt crimps (what I use now) | Already have them | Too big for the thin wires, joints pull out | ❌ for thin wire |
| Solder + adhesive heat-shrink | Works on any thin wire, no terminal to match | Needs the wire tied down either side or it can crack with vibration. Goes against my crimp-only rule | Leading option for the ignition |
| Solder sleeves | Quick, solder and insulation in one | Soft low-temperature solder, needs a heat gun, not a lighter | Signal wires only |
| Butt splices made for 26-22 AWG | Right size for thin wire | Need to buy, still relies on a good crimp | Backup |
| Screw terminal strip | Cheap | Screws can loosen with vibration, can cut thin strands | ❌ |
| **WAGO 221-2411 inline lever connector** | Clamp on each side, no tool, clear so I can see the wire. 0.2-4 mm², 450 V, 32 A, 11 mm strip, about 38p each + VAT for 5 or more | Not waterproof. I haven't found a vehicle vibration rating | Leading option for most small wires, not ordered |

## Where I'd use the WAGOs
- Yes: lights, switches, the 12 V side, signal wires, and the 72 V feed after the 3 A fuse
- No: main battery cables and motor phase wires (stay as bolted lugs), and the ignition
- All in one small sealed, labelled box, with the wires tied down either side

## Still to check
- My thinnest wire size. It needs to be at least 0.2 mm². The datasheets don't agree on the thin end: one version says 24-16 AWG, others say 18-14 AWG for fine-stranded.
- Pull test and wiggle test: WAGO vs solder vs crimp, on scraps of the same wire. Photos of the results.
- Whether they hold after vibration on the bike.

## Sources
- WAGO product page: https://wago.com/gb/installation-terminal-blocks-and-connectors/inline-splicing-connector-with-levers/p/221-2411
- WAGO datasheet, 2023 version (24-16 AWG): https://www.farnell.com/datasheets/4015214.pdf
- WAGO datasheet, 2022 version (18-14 AWG fine-stranded): https://www.farnell.com/datasheets/3699232.pdf
- Price: https://www.rapidonline.com/wago-221-2411-wago-221-inline-4mm-lever-connector-21-5343
