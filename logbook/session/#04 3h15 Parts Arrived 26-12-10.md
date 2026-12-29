# Session 04 - 10/12/26 - Parts Arrived
- Time in the garage (12/12): about 20:20 to 23:35, so roughly 3 h 15 min hands-on. Start time is taken from my first photo of the evening.
- Phase 3, waiting on parts before fitting brakes, fuses and pegs

## What I did
- 08/12: new rotor (Shimano SM-RT66 180mm) and D02S sintered pads arrived from Halfords.
- 10/12: Amazon/eBay parts arrived: Aongray ratchet crimper, Bolatus 80pc blade fuse kit, Heschen 3A gPV 10x38 1000V DC fuses, DEWIN PV fuse holders (in the box), M8 x 25 washers. Photo 01.
- 12/12: pegs arrived. Fitted the grip pins to both (photo 03). Started taking the adapter off one peg: socket and extension through the platform onto the adapter bolt head (photo 04).
- Adapters off. Mock-up fit of both pegs on the empty BB shell with a short bolt (photos 05-06): square washer on the shell face, peg end against it, round washer and bolt head inside the platform. The pegs sit out sideways like normal moto pegs. Not clamped yet, just checking position and clearance.
- DC-DC label (photo 07): VGEPS Y2-T721230, 360 W, IN 60/72 V (18-90 V), OUT 12 V 30 A max. Wires left to right match the label: red = In+, black = In-, black = Out-, yellow = Out+. 90 V max input is above my full-charge ~84 V, so it's in range. My load (~75 W) is about 1 A in at 72 V, so the 3 A gPV input fuse is fine.
- Brakes started: caliper off the adapter (photo 09). Next taking off the adapter, washers and standoffs (photo 10). The mount stack has white washers between the bolt heads and the adapter, which look like nylon/plastic. Hypothesis: a plastic washer in a clamped joint can creep and lose preload, which could be part of the caliper flex (FL-005). Check what they are and swap for steel.
- Adapter mount bolt measured (photos 11-12): pan-head slotted screw, about 33 mm under the head, with a ~3 mm white washer under the head that I'd added to stop the tip poking out towards the rotor. Plan: swap for a socket cap screw ~3 mm shorter (about 30 mm), with no plastic washer. Thread size to confirm (expect M6).
- Thread confirmed M6. Adapter off with its bolt stacks laid out (photo 13). The two stacks don't look the same: the top bolt has a white washer plus a grey washer before the standoff, the bottom bolt only a grey washer. If those washers sit between the frame plate and the standoff, they set how far out the adapter sits, and different stacks top and bottom would tilt the adapter relative to the rotor. Hypothesis for the rotor clearance (FL-006). Need to confirm the order on the bike and measure each standoff + washer stack.
- Rotor change needs the wheel out: axle nuts off on the first side (photo 14), torque plate and washers on the axle flats. Doing the other side next.
- Before pulling the wheel, photographed the motor cable routing for reassembly (photos 15-16). A zip tie at the axle exit pulls the cable away from the rotor so it doesn't get chewed again. The cable jacket next to the axle is already frayed from earlier rotor contact. Needs to go back exactly like this, and the jacket needs checking/sleeving.
- Set up to measure pack voltage (photo 17): controller on a cardboard box, meter on V DC (black in COM, red in INPUT, 10A empty), measuring across the controller B+ and B- terminals. Baseline for the DC-DC test.
- Fuse and holder labels (photo 18): Heschen HSPV-30, 3 A gPV, 1000 V DC, breaking capacity 33 kA, IEC 60269-6. DEWIN ZYPV-32X holder: 1000 V DC 32 A, wire range 18-8 AWG (1-10 mm²), terminal torque 2-2.5 Nm, "do not open under load". The fuse isn't polarised. My thin key/DC-DC wires may be under 18 AWG, so fold the strands or use a ferrule.
- Started the fused DC-DC test wiring: stripping the red feed wire for the fuse holder with a utility knife (photo 19). Main XT unplugged while wiring.
- Fuse holder wired (photo 20): red feed wire (ring lug on the far end) into the top of the ZYPV-32X, bottom of the holder to the DC-DC red In+. In-, Out- and yellow Out+ still free. Everything sitting on a plastic box lid. Fuse not in yet.
- Only had yellow (4-6 mm²) ring terminals. Temporary bench fix: trimmed the thick wire's strands down to fit the barrel snugly (the circuit only carries ~1 A, on a 3 A fuse). To redo properly with the right-size terminal. First go had the yellow lug in the crimper's red (0.5-1.5 mm²) die (photo 21). Wrong die, moved to the yellow (4-6) die.
- Yellow lug in the correct 4-6 die (photo 22), but closing the crimper fully didn't deform the barrel. Checking the crimper's ratchet/pressure adjustment and testing on a scrap terminal.
- ~22:00: getting frustrated. Things weren't working, the crimper wasn't squashing the lug, and I couldn't find tools because the garage had been tidied and everything moved. Decided not to push on with 72 V wiring while frustrated and tired. Lesson: stop HV work when you're rushing, and keep a fixed tool layout (shadow board / labelled box) so tidying doesn't cost a session.
- Found my old crimper (US.PRO 6813) and finished the test harness (photo 23): red feed with a ring lug for B+ into the fuse holder, then to DC-DC In+. DC-DC In- extended with a yellow butt splice to a black lead with a ring lug for B-. Out+ (yellow) and Out- (black) left free for the meter.
- Test harness bolted on (photo 24): red ring lug stacked on the controller B+ (temporary, terminal cover off), black ring lug on B-. Fuse holder and DC-DC taped to the cardboard. Main XT unplugged until ready.
- Powered up: main XT90 plugged in with the fuse in (photo 25). No smoke, no smell, fuse held. Next: meter on the DC-DC output.
- **DC-DC test PASSED (photo 27): 12.29 V DC on the output** (yellow Out+ to black Out-), with no load, fed from the pack through the 3 A gPV fuse. No heat, no smell, fuse intact. The converter isn't shorted and regulates properly. That closes FL-010 for no-load. Next: test it under load with the lights.
- Back to brakes after the DC-DC test: wheel out on the floor (rim marked 1.60x19), old wavy rotor still on, rotor bolts loosened (photo 28).
- Old rotor off (photo 29). The hub mounting face is dirty with grime and old residue, so clean it before the new rotor goes on. There's one spacer between the rotor and the hub. It sets where the rotor sits in the caliper, so it matters for the clearance problem (FL-006). Measure its thickness and put it back the same for now, so the new rotor starts from the same baseline.
- New rotor markings (photo 32): SM-RT66-M, Ø180, ROTATION arrow, Min. TH = 1.5 mm (replace below 1.5 mm).
- Rotor bolt bag (photo 33): 6 Torx rotor bolts with blue pre-applied threadlock (no extra Loctite needed) plus lock plates (each plate covers two adjacent bolts; bend the tabs up against the bolt heads after torquing). Shimano rotor bolt torque 2-4 Nm.
- New SM-RT66 going on the hub (photo 34): first lock plate fitted with "TOP" facing out under two bolts. The motor cable leaves the axle and runs over the rotor face, so the zip tie needs to hold it clear of the spinning rotor (the cable is stationary, the rotor turns with the hub).
- New rotor fitted to the wheel (photo 36). Wheel ready to go back in. Adapter, standoffs and bolts laid out on the cardboard.
- Reminders for reassembly (photo 37): throttle connector is unplugged from the controller, so reconnect it. The ignition wire has fallen out of its crimp again (FL-009 recurrence), so redo it properly before any powered test.
- ~22:50: trying to refit the rear wheel on my own in a packed garage (photo 38). The bike was hanging from the ratchet strap, the wheel, cable and parts were all going at once, and boxes were stacked everywhere. Too many things to hold at once. Lesson: get the bike stable and supported first (frame or swingarm on a block) so both hands are free, or get a second person for the wheel refit.
- ~23:05: **got the wheel back in on my own** (photos 40-41). Adapter back on its standoffs, axle nuts on both sides, caliper still hanging off. Still to do: pads, caliper on, cable zip-tied clear of the rotor, final axle torque, spin check.
- ~23:10: starting the pad change (photo 42). Caliper held off the adapter, split pin and pad pin visible.
- Old pads out (photo 43): two pads, pad spring and split pin laid out next to the new BP-D02S-MX box (photo 44). The pad shape matches the box. This is the FL-004 evidence. Still want a close-up, well-lit shot of the friction surfaces to judge contamination/glazing properly.
- New vs old pads side by side (photo 45): the new BP-D02S-MX are bronze-coloured sintered metal on clean backing plates, with a new split pin. The old pads are much darker. That could be contamination/glazing, or just a different compound (resin). Can't confirm which from the photo alone.
- New pads fitted into the caliper with the pin and split pin (photo 46). My hands were greasy from the wheel job while I was handling them, so if braking is weak after bed-in, pad contamination from tonight is a possible cause and needs ruling out separately from FL-004.
- Put the caliper over the new rotor without bolting it on and squeezed the lever (photo 47). Lever felt firm. That only shows the hydraulics push the pads onto the disc. It isn't a braking test, since nothing is reacting the torque yet.
- Pegs fitted (~23:35). The M8x190 bolts arrived. I didn't have a nut, so I took the M8 nut off my weight bench and used that. Pegs are on fully through the empty BB shell. Still to check and photograph: thread engagement (at least 1-2 threads past the nut), torque (~25 Nm), Loctite, whether it's a nylock or plain nut and its grade, and whether the pegs rotate when I stand on them. Bench is missing its nut until I replace it, so don't use it. Plan: buy M8 nylock nuts tomorrow (13/12), one for each peg, plus one to put back on the bench.
- Main battery line has no fuse, only the BMS. To-do before the road: DC-rated main fuse (~125-150 A) near the battery.
- Still waiting on the M8 x 190 grade 8.8 bolts for the pegs.

## How tonight actually went (12/12)
Tonight went from properly frustrated to triumphant.

**Frustration (~21:45-22:00).** Nothing seemed to work. The garage had been tidied and everything moved around, so I couldn't find my tools, including my old crimpers. The new ratchet crimper wasn't squashing the yellow lug (photo 22). The only terminals I had were the wrong size for my wire, so I had to trim strands to make a crimp work. I even blamed the crimper. I nearly packed it in for the night, and I noted that you shouldn't push on with 72 V work while you're frustrated.

**Fear (~22:00-22:10).** Once I found my old crimper and finished the harness, I was honestly scared to plug the XT in. This was the first time I'd put 72 V into something I'd wired myself, with a converter I'd previously thought might be shorted. I worried it would bang, burn or blow the fuse loudly. I went through it step by step instead: checked polarity, fuse in, holder closed, nothing on the output, probes ready, and the fuse holder lever as my off switch.

**Triumph (22:13).** Plugged it in. No smoke, no smell, fuse held. **The meter read 12.29 V** (photo 27). The converter works, my fused wiring works, and I did it properly and safely.

**What I took from it:** the fear came from not trusting my own setup. The answer was a fuse sized to protect the wire, checking polarity and planning how to switch it off before switching on. Next time: a fixed tool layout so a tidy-up can't derail a session.

At 23:32, once it was all back together, I felt accomplished and then straight away felt like I'd done nothing: changed a rotor, changed some pads, checked one converter. Writing down what actually got done is the fix for that feeling.

## Decisions made
- Blade fuse kit (photo 02) is for the 12 V side only (after the DC-DC), never the 72 V side, because blade fuses are only rated to 32 V. Lights feed: headlight + rear bar ~75 W at 12 V = ~6.3 A, so a 10 A blade on the 12 V output.
- Converter is OK, so I don't need to buy a new one.
- Order of work once everything's here: brakes first (safety), then fuses, then DC-DC powered test, then pegs.

## Related files
- `../../06-failure-log/failure-log.md` (FL-004, FL-006, FL-010)
- `#03 2h15 Settings Check & Rotor Chamfer 26-12-03.md` (peg parts decisions)

## Blockers / open questions
- Peg bolts not here yet.
- Need a red/blue/yellow insulated ring terminal kit for proper crimps on thin wires.
- No main fuse on the battery line (BMS only).
- Reconnect the throttle. Redo the ignition crimp (FL-009). Remove the temporary DC-DC test lug from B+ and refit the terminal cover.
- Old pads still to photograph (FL-004 evidence), then fit the new D02S pads and put the wheel and caliper back in.

## Next session
- Old pads out and photographed (FL-004 evidence), measure old rotor, fit new rotor + pads (Loctite on rotor bolts, no grease), check clearance (FL-006), bed in.
- Fuse holders zip-tied on the key feed and DC-DC input, 3A gPV each, fuse in last.
- DC-DC fused no-load test (12-14 V = pass).

## Photo log
| # | File | What it shows |
|---|---|---|
| 01 | [01-parts-delivery-fuses-crimper-washers.jpg](media/26-12-10/01-parts-delivery-fuses-crimper-washers.jpg) | Delivery: ratchet crimper, 80pc blade fuses, Heschen gPV fuses, box with the DEWIN holders, M8 x 25 washers. |
| 02 | [02-blade-fuse-kit-12v-side-only.jpg](media/26-12-10/02-blade-fuse-kit-12v-side-only.jpg) | Bolatus 80pc blade fuse kit (standard + mini, 2-40 A). For the 12 V side only. |
| 03 | [03-pegs-arrived-pins-fitted.jpg](media/26-12-10/03-pegs-arrived-pins-fitted.jpg) | Both CNC pegs with the grip pins fitted, Harley-style adapters still attached. |
| 04 | [04-removing-peg-adapter-bolt-socket-inside-platform.jpg](media/26-12-10/04-removing-peg-adapter-bolt-socket-inside-platform.jpg) | Undoing the peg's adapter bolt with a socket and extension through the platform opening. The bolt runs along the peg into the adapter. |
| 05 | [05-peg-mock-up-fit-side-a.jpg](media/26-12-10/05-peg-mock-up-fit-side-a.jpg) | Mock-up: peg held on the BB shell, bolt head and washer inside the platform, peg sticking out sideways. |
| 06 | [06-peg-mock-up-fit-square-washer-on-shell.jpg](media/26-12-10/06-peg-mock-up-fit-square-washer-on-shell.jpg) | Mock-up from the other side: square washer between the shell face and the peg end, short temporary bolt and round washer inside the platform. |
| 07 | [07-dcdc-label-vgeps-y2-t721230.jpg](media/26-12-10/07-dcdc-label-vgeps-y2-t721230.jpg) | DC-DC converter label: VGEPS Y2-T721230, 60/72 V in (18-90 V), 12 V 30 A out; wires red In+, black In-, black Out-, yellow Out+. |
| 08 | [08-kit-laid-out-rotor-pads-fuses-holders.jpg](media/26-12-10/08-kit-laid-out-rotor-pads-fuses-holders.jpg) | Everything laid out: Shimano SM-RT66 180mm rotor, BP-D02S-MX sintered pads, Heschen 3A gPV 10x38 fuses, DEWIN ZYPV-32X holders, Aongray crimper, blade fuse kit, DC-DC. |
| 09 | [09-caliper-off-mount-bolts-out.jpg](media/26-12-10/09-caliper-off-mount-bolts-out.jpg) | Caliper unbolted from the adapter, the two mount bolts in hand. Adapter on its standoffs behind it. |
| 10 | [10-adapter-standoffs-white-washers.jpg](media/26-12-10/10-adapter-standoffs-white-washers.jpg) | Adapter on its standoffs, with white (possibly plastic) washers under the bolt heads. Rotor and hub behind. |
| 11 | [11-adapter-bolt-and-white-washer.jpg](media/26-12-10/11-adapter-bolt-and-white-washer.jpg) | One of the adapter mount bolts and the white washer from under its head. |
| 12 | [12-adapter-bolt-measured-33mm.jpg](media/26-12-10/12-adapter-bolt-measured-33mm.jpg) | Same bolt with the washer, against the tape: about 33 mm of shank under the head. |
| 13 | [13-adapter-off-stack-laid-out.jpg](media/26-12-10/13-adapter-off-stack-laid-out.jpg) | Adapter removed with both bolt stacks: top = bolt, white washer, grey washer, standoff; bottom = bolt, grey washer, standoff. The stacks differ. |
| 14 | [14-axle-nuts-off-non-rotor-side.jpg](media/26-12-10/14-axle-nuts-off-non-rotor-side.jpg) | Axle nuts off one side of the QS205 hub. Torque plate on the axle flats in the dropout, nuts and adapter parts on the cardboard. |
| 15 | [15-reassembly-ref-cable-zip-tie-at-axle.jpg](media/26-12-10/15-reassembly-ref-cable-zip-tie-at-axle.jpg) | Reassembly reference: motor cable leaving the axle, with the zip tie holding it away from the rotor. Frayed jacket visible at the exit. |
| 16 | [16-reassembly-ref-cable-routing-away-from-rotor.jpg](media/26-12-10/16-reassembly-ref-cable-routing-away-from-rotor.jpg) | Reassembly reference from below: cable loop routed away from the rotor, torque plate and axle on the dropout. |
| 17 | [17-bench-setup-pack-voltage-measurement.jpg](media/26-12-10/17-bench-setup-pack-voltage-measurement.jpg) | Bench setup for the pack voltage check: Fardriver on a cardboard box with B+/B- connected, meter set to DC V. Wheel out of the bike. |
| 18 | [18-heschen-3a-gpv-and-zypv32x-holder-labels.jpg](media/26-12-10/18-heschen-3a-gpv-and-zypv32x-holder-labels.jpg) | Heschen HSPV-30 3 A gPV 1000 V DC fuse next to the open ZYPV-32X holder showing its ratings (18-8 AWG, 2-2.5 Nm, do not open under load). |
| 19 | [19-stripping-wire-for-fuse-holder.jpg](media/26-12-10/19-stripping-wire-for-fuse-holder.jpg) | Stripping the red feed wire for the fuse holder. Controller on the box behind with the main XT unplugged. |
| 20 | [20-dcdc-fuse-holder-wired-input-side.jpg](media/26-12-10/20-dcdc-fuse-holder-wired-input-side.jpg) | Fused DC-DC test wiring: red feed into the top of the fuse holder, bottom of the holder to the DC-DC red In+. Two blacks and the yellow output still free. Meter ready. |
| 21 | [21-crimper-yellow-lug-in-wrong-die.jpg](media/26-12-10/21-crimper-yellow-lug-in-wrong-die.jpg) | Aongray crimper with a yellow ring terminal sitting in the top (red, 0.5-1.5 mm²) die. Wrong die; yellow goes in the bottom 4-6 die. |
| 22 | [22-yellow-lug-in-4-6-die-not-crimping.jpg](media/26-12-10/22-yellow-lug-in-4-6-die-not-crimping.jpg) | Yellow ring terminal in the 4-6 mm² die. Crimper closed but the barrel wasn't squashed. Investigating. |
| 23 | [23-dcdc-test-harness-ring-lugs-ready.jpg](media/26-12-10/23-dcdc-test-harness-ring-lugs-ready.jpg) | Finished DC-DC test harness: red ring lug (to B+) through the fuse holder to In+, In- butt-spliced to a black ring lug (to B-), yellow Out+ and black Out- free for the meter. US.PRO crimper used. |
| 24 | [24-dcdc-test-wired-to-controller-b-plus-b-minus.jpg](media/26-12-10/24-dcdc-test-wired-to-controller-b-plus-b-minus.jpg) | Test harness on the Fardriver: red test lug stacked on B+, black on B-, cover off. Fuse holder and DC-DC taped to the box. Main XT90 unplugged. Motor phases disconnected (wheel out). |
| 25 | [25-dcdc-test-powered-xt-connected.jpg](media/26-12-10/25-dcdc-test-powered-xt-connected.jpg) | Main XT90 connected, the DC-DC fed through the 3 A gPV fuse from B+/B-. Nothing on the output. No smoke, fuse intact. |
| 26 | [26-dcdc-test-powered-overview.jpg](media/26-12-10/26-dcdc-test-powered-overview.jpg) | Overview of the powered test: battery XT90 connected, harness on the controller, DC-DC with yellow Out+ and black Out- free for the meter. |
| 27 | [27-dcdc-output-12-29v-pass.jpg](media/26-12-10/27-dcdc-output-12-29v-pass.jpg) | **Pass:** meter on V DC reading 12.29 V across the DC-DC output (red probe on yellow Out+, black on Out-). No load, fed through the 3 A gPV fuse from the pack. |
| 28 | [28-wheel-out-old-rotor-bolts-loosened.jpg](media/26-12-10/28-wheel-out-old-rotor-bolts-loosened.jpg) | Rear wheel out (QS205 hub, 1.60x19 rim) with the old wavy rotor still fitted, bolts loosened. Motor cable coming out of the axle. |
| 29 | [29-old-rotor-off-hub-face-dirty.jpg](media/26-12-10/29-old-rotor-off-hub-face-dirty.jpg) | Old wavy rotor lifted off the QS205 hub. Dirty hub mounting face and bolt holes. One spacer found between the rotor and the hub. |
| 30 | [30-old-rotor-vs-new-sm-rt66-box.jpg](media/26-12-10/30-old-rotor-vs-new-sm-rt66-box.jpg) | Old wavy rotor next to the new Shimano SM-RT66 180 mm (still boxed). The old braking track is discoloured. |
| 31 | [31-new-sm-rt66-rotor-unboxed.jpg](media/26-12-10/31-new-sm-rt66-rotor-unboxed.jpg) | New Shimano SM-RT66 180 mm rotor out of the box, orange rotation arrow visible. Wheel on the floor behind. |
| 32 | [32-sm-rt66-markings-180-min-1-5-rotation.jpg](media/26-12-10/32-sm-rt66-markings-180-min-1-5-rotation.jpg) | New rotor close-up: SM-RT66-M, Ø180, rotation arrow, Min. TH = 1.5. |
| 33 | [33-sm-rt66-bolts-and-lock-plates.jpg](media/26-12-10/33-sm-rt66-bolts-and-lock-plates.jpg) | SM-RT66 hardware bag: lock plates at the top, Torx rotor bolts with blue pre-applied threadlock at the bottom. |
| 34 | [34-new-rotor-on-hub-lock-plate-top.jpg](media/26-12-10/34-new-rotor-on-hub-lock-plate-top.jpg) | New SM-RT66 on the QS205 hub, first lock plate ("TOP" side up) under two Torx bolts. Motor cable exits the axle right over the rotor. |
| 35 | [35-new-rotor-all-six-bolts-lock-plates.jpg](media/26-12-10/35-new-rotor-all-six-bolts-lock-plates.jpg) | New SM-RT66 fitted: all six new Torx bolts in, three lock plates fitted. Rotation arrow on the right. |
| 36 | [36-wheel-ready-new-rotor-adapter-parts.jpg](media/26-12-10/36-wheel-ready-new-rotor-adapter-parts.jpg) | Rear wheel with the new SM-RT66 fitted, ready to go back in. Adapter and mount hardware on the cardboard. |
| 37 | [37-throttle-unplugged-ignition-crimp-failed.jpg](media/26-12-10/37-throttle-unplugged-ignition-crimp-failed.jpg) | Reminder photo: throttle plug disconnected at the controller, and the ignition wire has pulled out of its crimp again. |
| 38 | [38-cramped-garage-refitting-wheel.jpg](media/26-12-10/38-cramped-garage-refitting-wheel.jpg) | What working conditions actually look like: bike hanging from the strap, wheel on the floor, boxes stacked all round, trying to hold it all at once. |
| 39 | [39-lining-up-wheel-into-swingarm.jpg](media/26-12-10/39-lining-up-wheel-into-swingarm.jpg) | Trying to line the wheel up with the swingarm dropouts on my own: swingarm hanging low, wheel held between my legs, axle and cable loose. |
| 40 | [40-wheel-back-in-rotor-side-caliper-off.jpg](media/26-12-10/40-wheel-back-in-rotor-side-caliper-off.jpg) | Wheel back in, rotor side: new SM-RT66 in place, adapter back on its standoffs, axle nut on, caliper unbolted and hanging. Motor cable leaving the axle next to the rotor. |
| 41 | [41-wheel-back-in-non-rotor-side-axle-nuts.jpg](media/26-12-10/41-wheel-back-in-non-rotor-side-axle-nuts.jpg) | Wheel back in, other side: axle in the dropout with torque plate and nuts on. |
| 42 | [42-caliper-off-before-pad-change.jpg](media/26-12-10/42-caliper-off-before-pad-change.jpg) | Caliper off, about to change the pads. Split pin and pad pin visible. New rotor behind. |
| 43 | [43-old-pads-out-spring-split-pin.jpg](media/26-12-10/43-old-pads-out-spring-split-pin.jpg) | **FL-004 evidence:** old pads out, friction side up, with the pad spring and split pin. Next to the new BP-D02S-MX box. |
| 44 | [44-new-bp-d02s-mx-pads-caliper-empty.jpg](media/26-12-10/44-new-bp-d02s-mx-pads-caliper-empty.jpg) | New Shimano BP-D02S-MX metal pads, with the empty caliper and new rotor behind. |
| 45 | [45-new-sintered-vs-old-pads.jpg](media/26-12-10/45-new-sintered-vs-old-pads.jpg) | New BP-D02S-MX sintered pads (bronze, top) with a new split pin, next to the old dark pads, old spring and old split pin (bottom). |
| 46 | [46-new-pads-in-caliper-ready-to-mount.jpg](media/26-12-10/46-new-pads-in-caliper-ready-to-mount.jpg) | New pads fitted in the caliper, held next to the new rotor and the adapter, ready to mount. |
| 47 | [47-caliper-on-rotor-unbolted-squeeze-test.jpg](media/26-12-10/47-caliper-on-rotor-unbolted-squeeze-test.jpg) | Caliper with new pads sitting over the new rotor, not bolted, lever squeeze test. Motor cable loops below the rotor and still needs tying clear. |
| 48 | [48-overview-wheel-in-caliper-on-rotor.jpg](media/26-12-10/48-overview-wheel-in-caliper-on-rotor.jpg) | Overview at 23:15: rear wheel back in with the new rotor, caliper sitting on the rotor (not bolted yet), pegs mocked up at the BB, front held up with a strap, controller and harness out on the box. |
| 49 | [49-me-with-the-bike-2315.jpg](media/26-12-10/49-me-with-the-bike-2315.jpg) | Me with the bike at 23:15. Front end held up from the roof frame with a ratchet strap, wheel back in, new brake on, pegs mocked up. |
| 50 | [50-me-with-the-bike-side-2316.jpg](media/26-12-10/50-me-with-the-bike-side-2316.jpg) | Me with the bike from the side at 23:16: battery, harness and controller out on the box, pegs mocked up. |
