# Caliper Adapter Bolt Selection - Raw Decision Notes (12/12/26)

_Raw notes captured at the time of the decision. To be written up properly as a trade study for the documentation pack later. Screenshots of the options are in `caliper-bolt-selection-evidence/`._

## Problem
The brake adapter is held on by pan-head slotted M6 screws, about 33 mm long. The tip was poking out towards the rotor, so I'd packed it with a ~3 mm white (possibly plastic) washer under the head to pull it back. A plastic washer in a clamped joint can creep and lose preload (possible part of the caliper flex, FL-005). The slotted head is also hard to torque properly. The two bolt stacks were also different top vs bottom (Session 04 photo 13), which might tilt the adapter (FL-006, hypothesis).

## Requirements
- M6 thread (confirmed with a nut)
- Length that puts the tip where it is now without the washer: 33 - 3 = ~30 mm
- Still at least ~9 mm (1.5 x d) of thread engaged in the adapter
- Hex drive so it can be torqued properly (6-8 Nm, blue Loctite)
- No plastic in the clamp stack
- Strength well above what 6-8 Nm into aluminium needs
- Cheap, UK delivery

## Options considered
| Option | Spec | Price | Notes | Decision |
|---|---|---|---|---|
| Keep the original + washer | M6 x 33 pan head slotted, plastic washer | £0 | Plastic washer creep, poor drive, tip close to rotor | ❌ |
| Bolt Base A2 stainless socket cap, DIN 912 (screenshot 01) | M6 x 30, A2-70 | £4.22 / 5 | Strong enough for 6-8 Nm into aluminium (the aluminium thread is the limit, not the bolt). Lower strength than 10.9 and needs Loctite against galvanic corrosion with aluminium | Acceptable |
| **Kay's Fasteners flanged button head, 10.9 black (screenshot 02)** | **M6 x 30, 10.9** | **£3.29 / 5** | Higher grade, cheaper, and the flange works as a built-in steel washer, replacing the plastic one. Smaller 4 mm hex, so it can round out if over-torqued | ✅ chosen |
| Same 10.9 flanged button, M6 x 35 | backup length | ~£3 | In case the white washer turns out to be a spacer between the frame plate and the standoff, not just under the head | Possible extra |

## Decision
M6 x 30 10.9 black flanged button head (Kay's Fasteners, eBay). Fit with blue Loctite, 6-8 Nm, no plastic washers.

## Still to check
- Where exactly the white washer sat (under the head, or between the frame plate and the standoff). If it was a spacer, the length and the adapter position change.
- Measure both standoffs and both washer stacks, to see if the adapter was tilted.
- After fitting: tip clearance to the rotor, and enough thread engagement.
