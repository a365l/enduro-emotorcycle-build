# Session 05 - 28/12/26 - Peg Nyloc Nut
- Time in the garage: about 19:50 to 01:36, so roughly 5 h 45 min, no breaks. Taken from my first and last photos.
- Phase 3, finishing the peg conversion

## What I did
- Swapped the M8 nut on the peg bolt for a nyloc (photo 01). The old one was the nut I borrowed off my weight bench on 12/12 (Session 04).
- The bolt comes well past the nut, with several threads showing, so the nylon is fully engaged.
- Started on the headlight. It has 3 wires in a 3-pin plug: red, black and green (photos 03-04). Not powered yet. Plan is to run it off the DC-DC through a switch.
- Looked at where to feed the DC-DC from. Controller B+ already has two lugs on it, the main battery lead and the ignition feed (photo 05). The DC-DC input is already wired with its inline fuse and ring lugs, so I'm considering stacking it as a third lug.
- Checked the DC-DC test harness before reusing it (photo 06). The yellow butt splice on the black input wire has strands sticking out at both ends and a split in the sleeve. This was the joint from the 12/12 test.
- ~20:10: insulated that splice with green heat-shrink and melted it down with a lighter (photo 07). The joint itself was good, so I kept it and just covered it cleanly. It's the DC-DC input negative, so the green is only the shrink colour, not an earth.
- ~20:15: feeling a bit lost. Everything feels fragile, my crimps keep coming out, and it's a really tight space to work in. Also found two loose wires at the controller and I'm not sure where they came from (FL-011).
- New caliper bolts arrived for front and back, a mix of black flanged button heads and black socket caps, plus spare nylocs in the same package (photo 08). The nyloc on the pegs came from this package. Bolts not fitted yet. Can't remember the size, the ones I picked in the trade study were M6 x 30 10.9.
- ~20:21: redoing the red wire into the fuse holder (photo 09, before). Too much bare wire is showing. It was fine as a temporary setup for the 12/12 test, but it can't go inside the bike like that, so I'm trimming it and clamping it properly.
- 20:23: fuse holder wire trimmed and clamped again (photo 10, after). The insulation now goes right up into the holder, with no bare wire hanging out like before.
- ~20:24: looked for a better way to join my wires, since the crimps keep failing. Wanted something with a clamp on each side like the fuse holder. Found WAGO 221-2411 inline lever connectors, which look like the best option for most of the small wires. Not ordered or tested yet. Notes are in the trade studies.
- 20:29: continuity test on the DC-DC input harness **passed**, everything unplugged. Didn't write down the readings or take a photo of the meter.
- 20:44: took the throttle and mirror off the right side of the bars (photo 13). Next I'm taking off the old horn and indicator switches and replacing them with two double switches.
- 20:52: test-fitted the new double switch on the bar (photos 14-15). The clamp screws don't reach far enough to do up. Plan is to take some of the plastic away with a file and rotary file so it fits. Bar diameter at that spot not measured yet.
- 20:55: switch off the bar and the clamp apart, ready to file (photo 16). It's held on by two short self-tapping screws into plastic. Using a burr in the drill.
- ~21:08: the double switch doesn't fit these bars, so I'm not using it here. Switched to a different pod with light, left/right indicators and horn buttons (photo 18). There's no official wiring diagram. The only wire colours I found are in a buyer's review on AliExpress (photo 17). Treating that as a starting point, not proof, until I've checked it with the meter.
- 21:13: found the pod's own listing (photos 20-21). It's a Wuxing DK336, 36/48 V, for 22.2 mm bars, with a wire list. It disagrees with the review on the light wires: the listing says yellow in and white out, the review says white in and yellow out. Another shop agrees with the review. Need to test it on fused 12 V before joining anything.
- 21:37: new switch pod fitted on the right side, and the throttle, mirror and grip are back on (photo 22). It's mounted with the horn at the top and the light at the bottom, so it's upside down compared to the listing. The pod's wires aren't connected yet.
- 21:39: multimeter test on the switch pod. White and yellow are the two wires for the light button. Just doing the front light for now, the horn and indicators can wait. No photo of the meter.
- 21:42: looked up what the headlight's wires do, before connecting anything. Several listings for the same type (4 LEDs, 3-pin plug, red/black/green) say green is the light, red is a built-in horn and black is ground. That's different from what I assumed on 21/11 (red + for the light). Still to test on fused 12 V.
- 21:45: tested the horn button with the meter too, orange to brown, and it passed (photo 23). The old setup had a horn on it somewhere, which fits with the headlight having one built in. Next: wire up the light and horn.
- 22:15: got a mini blade fuse out for the 12 V side (photo 24), then got stuck on how to connect it, because I don't have a proper holder for it to hand.
- 22:16: joined the switch's yellow and brown to a 3-pin lead that plugs into the headlight (photo 25), using red butt crimps. The lead's own colours are different to the headlight's (red, white, black going to green, black, red), so they need checking through the plug with the meter.
- 22:25: put red butt connectors on the DC-DC's two output wires (photos 26-27), so there are no bare ends left on them. Definitely one of my cleaner electrical jobs.
- 22:33: light and horn joined up to the DC-DC (photo 28), not powered yet. The 12 V fuse isn't in, white and orange go straight to the DC-DC's yellow for now. The switch's spare pins still need covering.
- 22:41: controller cover back on, DC-DC moved off the terminals and connected through its 72 V fuse holder, and the switch's spare pins taped up (photo 29). Still no 12 V fuse in the light feed.
- **22:42: the headlight works (photo 30).** Running off the 72 V pack through the DC-DC and the new switch. I was not thinking that was gonna work.
- Horn works too, from the new horn button. It's a little quiet. Hypothesis: it might be a 36 V light and horn running on 12 V. But it's good, it works, I'm happy.
- 22:46: calling it done was premature. The 12 V side isn't linked to the ignition, so it's always on whenever the battery cable is in. That's because the DC-DC is fed straight from B+.
- 23:17: everything packed into the frame: battery, controller, DC-DC and its fuse holder (photo 31). Side panel still off.
- 23:29: did the switch wiring wrong. I hardwired it, so the cable can't be managed through the hole and there's no way to get in with the panel on. Cut the switch cable. Plan is to put a JST plug in it, so one end goes through the hole and plugs into the other.
- Lesson: put a plug wherever a cable goes through the frame, and route it before joining anything.
- 23:30: battery unplugged. Both cut ends of the switch cable stripped back and a 3-pin JST pair ready to go in (photo 32).
- 23:42: first half of the switch plug done with red butt crimps (photo 33). White + orange, brown and yellow only, the other four aren't used for now.
- 23:54: both halves of the switch plug crimped (photo 35), so the switch can now be unplugged from the frame. Battery still unplugged. Spare wires still to seal, and not tested through the new plug yet.
- 00:20 (29/12): new bolts in on the rear brake adapter (photos 36-37), replacing the old slotted ones. The white washers are still under the heads. Torque and Loctite not recorded.
- 01:21 (29/12): a round 2-pin plug has come apart, both wires off at the pins (photo 38). Need to work out which pin is + and which is - before it's soldered again.
- 01:27: the broken plug is the charger's. Fitted it to the bike's charge port to match the pins up. It only fits one way, and pin 1 is +, pin 2 is - (photo 39). Meter reading not recorded yet.
- Lesson: don't plug a broken plug into the port. The port is live, so the bare stubs on the back are live too.
- 01:36: soldered the charger plug (photo 40). One of my best solders ever. Usually the wire doesn't heat up enough and I'm just dumping molten solder on top. This time the metal got hot enough and I saw the solder seep in, which I never usually see. Not insulated or tested yet.
- About 00:57: finished for the night. Side panels on, bike off the strap and standing on its own. Sat on it, tried the pegs, and the light came on with the new switch plug in.

## How tonight actually went
It was pure work, no breaks, and it's kind of incredible that I didn't get bored. Around 20:15 I felt lost and like everything was breakable. By 22:42 the headlight was on, and I was not thinking that was gonna work. Must really want to ride this bike.

## Decisions made
- Nyloc instead of a plain nut, because it won't vibrate loose.

## Related files
- `#04 3h15 Parts Arrived 26-12-10.md` (pegs first fitted)
- `#03 2h15 Settings Check & Rotor Chamfer 26-12-03.md` (peg parts decisions)
- `../../06-failure-log/failure-log.md` (FL-009 crimps, FL-011 loose wires)
- `../../02-trade-studies/caliper-bolt-selection-raw-notes.md` (why I picked these bolts)
- `../../02-trade-studies/wire-joining-raw-notes.md` (ways to join thin wires)

## Blockers / open questions
- In photo 01 the square washer sits off-centre on the BB shell, and part of the shell opening shows above it. The M8 bolt is much thinner than the shell bore, so nothing centres it. Check both sides and re-centre if it's off.
- The bolt is only part-threaded. Check the nut is clamping the stack and hasn't run out of thread. If it has, add a washer.
- Torque not recorded (target about 25 Nm).
- Load test not recorded: stand on each peg and see if it rotates. Only friction holds them.
- Headlight and horn both work on the DC-DC's 12 V. The horn is quiet. Check the lamp for a voltage rating.
- Voltage and current with the light on not measured yet.
- DC-DC negative splice: pull test not recorded yet. Continuity passed, but no reading written down.
- DC-DC output wires are marked 2.5 mm², but red terminals are for 0.5-1.5 mm². Tug test not recorded yet.
- Fuse holder clamp: tug test not recorded yet.
- New rear adapter bolts are in with the white washers still under the heads. The plan was no plastic in the clamp. Check what the washers are, thread engagement, torque and rotor clearance.
- New switch pod (DK336): sources disagree on whether white or yellow is the light input. Still to map with the meter and test on fused 12 V. No current rating found. Table is in `wiring-key.md`.
- The 12 V side blade fuses were bought without a holder. The holder was on the first shopping list but got dropped from the final order. Use a spare DEWIN holder with a 3 A tube fuse for now.
- DC-DC stays on with the key off. Move its fused red feed from B+ to the spare `ACC 72V SW` lead on the switched side of the key, after redoing the ignition crimp (FL-009). Unplug the XT90 until then.
- Switch cable is cut. Only 3 lines are needed for now: 12 V in (white + orange), light out (yellow), horn out (brown). So a 3-pin plug is enough until I fit indicators.

## Next session
- Check the thinnest wire size, then pull-test WAGO, solder and crimp joints against each other.
- Do the checks above, with photos of both sides and the torque value.

## Photo log
| # | File | What it shows |
|---|---|---|
| 01 | [01-peg-nyloc-nut-fitted.jpg](media/26-12-28/01-peg-nyloc-nut-fitted.jpg) | New nyloc on the peg bolt, round washer behind it inside the platform, several threads past the nut. Square washer between the peg and the BB shell, sitting off-centre. Some of the black finish is worn off the peg by the opening. |
| 02 | [02-overview-bike-peg-fitted.jpg](media/26-12-28/02-overview-bike-peg-fitted.jpg) | Overview from the back: rear wheel in, peg fitted, rear held by the ratchet strap, controller and harness sitting out on top of the frame. |
| 03 | [03-headlight-3-wire-plug.jpg](media/26-12-28/03-headlight-3-wire-plug.jpg) | 3-pin plug with red, black and green wires, for the headlight. |
| 04 | [04-headlight-on-fork.jpg](media/26-12-28/04-headlight-on-fork.jpg) | The headlight on the fork, above the front tyre. |
| 05 | [05-controller-b-plus-two-lugs.jpg](media/26-12-28/05-controller-b-plus-two-lugs.jpg) | Fardriver terminals with the cover off. Two lugs stacked on B+ (red), battery lead on B- (black), and the three phase wires. |
| 06 | [06-dcdc-negative-splice-strands-out.jpg](media/26-12-28/06-dcdc-negative-splice-strands-out.jpg) | Yellow butt splice on the DC-DC black input wire: loose strands at both ends and a split in the sleeve. The other black wire (output) has a bare, frayed end. |
| 07 | [07-dcdc-negative-splice-heat-shrunk.jpg](media/26-12-28/07-dcdc-negative-splice-heat-shrunk.jpg) | Same splice covered with green heat-shrink. Heat-shrink pack in my hand, DC-DC output ends still bare, red feed going into the fuse holder. |
| 08 | [08-caliper-bolts-and-nylocs-arrived.jpg](media/26-12-28/08-caliper-bolts-and-nylocs-arrived.jpg) | Bag of new black caliper bolts (flanged button heads and socket caps) with spare nyloc nuts. Box of red ring terminals behind. |
| 09 | [09-fuse-holder-wire-exposed-before.jpg](media/26-12-28/09-fuse-holder-wire-exposed-before.jpg) | Before: red feed into the fuse holder with bare wire and a few loose strands showing outside the clamp. |
| 10 | [10-fuse-holder-wire-after.jpg](media/26-12-28/10-fuse-holder-wire-after.jpg) | After: red feed trimmed, with the insulation going into the fuse holder. Red ring lug on the other end. |
| 11 | [11-fuse-holder-converter-side.jpg](media/26-12-28/11-fuse-holder-converter-side.jpg) | Other side of the fuse holder: the converter's red wire goes in with no bare wire showing. Splice covered in green heat-shrink. Yellow and black output ends still bare. |
| 12 | [12-dcdc-input-harness-overview.jpg](media/26-12-28/12-dcdc-input-harness-overview.jpg) | The whole DC-DC input harness laid out: ring lugs for B+ (red) and B- (black), fuse holder on the red, covered splice on the black, then the converter. Output ends still bare. Meter, US.PRO crimper and tape on the box lid. |
| 13 | [13-right-bar-stripped-for-new-switches.jpg](media/26-12-28/13-right-bar-stripped-for-new-switches.jpg) | Right side of the handlebar stripped bare to swap the old switches for two double switches. Controller and harness on top of the frame. |
| 14 | [14-new-switch-clamp-gap-closeup.jpg](media/26-12-28/14-new-switch-clamp-gap-closeup.jpg) | Close-up of the new switch housing against the bar, before any filing. |
| 15 | [15-new-switch-test-fit-on-bar.jpg](media/26-12-28/15-new-switch-test-fit-on-bar.jpg) | New two-button switch test-fitted on the bar near the bend by the stem. Clamp not done up, because the screws don't reach. |
| 16 | [16-switch-clamp-apart-with-burr.jpg](media/26-12-28/16-switch-clamp-apart-with-burr.jpg) | Switch housing, loose clamp half and short self-tapping screws, before filing. Rotary burr in the drill. |
| 17 | [17-switch-pod-review-wire-colours.jpg](media/26-12-28/17-switch-pod-review-wire-colours.jpg) | Buyer's review listing the switch pod's wire colours. Not official and not checked by me yet. |
| 18 | [18-new-switch-pod-light-indicators-horn.jpg](media/26-12-28/18-new-switch-pod-light-indicators-horn.jpg) | The switch pod: light button on top, left and right indicators, horn at the bottom. |
| 19 | [19-switch-pod-wires-and-pins.jpg](media/26-12-28/19-switch-pod-wires-and-pins.jpg) | The pod's thin coloured wires with metal pins already crimped on from the factory. |
| 20 | [20-dk336-listing-wire-colours.jpg](media/26-12-28/20-dk336-listing-wire-colours.jpg) | Wire list from the DK336 listing: yellow is headlight input, white is headlight output. The opposite of the review in photo 17. |
| 21 | [21-dk336-listing-specs.jpg](media/26-12-28/21-dk336-listing-specs.jpg) | Full DK336 listing: 36/48 V, 22.2 mm bar, IP54, 1.5 m cable. No current rating given. |
| 22 | [22-switch-pod-fitted-bars-back-together.jpg](media/26-12-28/22-switch-pod-fitted-bars-back-together.jpg) | Bars back together: new switch pod next to the throttle, both mirrors on, the old screen off. Pod wires hanging loose, not connected. |
| 23 | [23-testing-switch-pod-with-meter.jpg](media/26-12-28/23-testing-switch-pod-with-meter.jpg) | Checking the switch pod's wires with the meter probes, pod fitted on the bars. |
| 24 | [24-mini-blade-fuse-for-12v-side.jpg](media/26-12-28/24-mini-blade-fuse-for-12v-side.jpg) | Purple mini blade fuse from the kit, for the 12 V light and horn feed. |
| 25 | [25-switch-joined-to-headlight-plug.jpg](media/26-12-28/25-switch-joined-to-headlight-plug.jpg) | Switch yellow crimped to the lead's red, switch brown to the lead's black, white left free. Lead plugged into the headlight. |
| 26 | [26-dcdc-harness-output-splices-overview.jpg](media/26-12-28/26-dcdc-harness-output-splices-overview.jpg) | DC-DC harness with red butt connectors on both output wires, fuse holder on the 72 V side. |
| 27 | [27-dcdc-output-splices-closeup.jpg](media/26-12-28/27-dcdc-output-splices-closeup.jpg) | Close-up of the output butt connectors. The black wire is printed 2.5 mm². Copper offcuts on the box lid. |
| 28 | [28-light-and-horn-wired-before-power.jpg](media/26-12-28/28-light-and-horn-wired-before-power.jpg) | Light and horn wiring joined up, before any power. No 12 V fuse in the line yet, and the switch's four spare pins are still bare above the controller terminals. |
| 29 | [29-cover-on-converter-moved.jpg](media/26-12-28/29-cover-on-converter-moved.jpg) | Overview: controller cover on, DC-DC moved to the side, spare switch pins taped. |
| 30 | [30-headlight-working-first-light.jpg](media/26-12-28/30-headlight-working-first-light.jpg) | **Pass:** headlight on, powered from the 72 V pack through the DC-DC. |
| 31 | [31-everything-packed-in-frame.jpg](media/26-12-28/31-everything-packed-in-frame.jpg) | Battery, controller, DC-DC and fuse holder all inside the frame, side panel hanging open. |
| 32 | [32-switch-cable-cut-jst-plug-ready.jpg](media/26-12-28/32-switch-cable-cut-jst-plug-ready.jpg) | Cut switch cable, both ends, with the 3-pin JST pair on top of the frame. Battery plug apart. |
| 33 | [33-switch-side-of-jst-plug-crimped.jpg](media/26-12-28/33-switch-side-of-jst-plug-crimped.jpg) | One half of the 3-pin plug: switch white + orange to plug white, brown to plug red, yellow to plug yellow. |
| 34 | [34-frame-side-of-jst-plug-started.jpg](media/26-12-28/34-frame-side-of-jst-plug-started.jpg) | Second half of the plug started: 12 V feed crimped to the plug's orange. Blue and grey still to do. |
| 35 | [35-both-halves-of-switch-plug-done.jpg](media/26-12-28/35-both-halves-of-switch-plug-done.jpg) | Both halves of the 3-pin switch plug finished, switch side on top of the frame, frame side in my hand. |
| 36 | [36-new-adapter-bolts-fitted-edge-view.jpg](media/26-12-28/36-new-adapter-bolts-fitted-edge-view.jpg) | New black button-head bolts in the rear brake adapter, from behind. White washers under both heads, standoffs, caliper and rotor. |
| 37 | [37-new-adapter-bolts-fitted-side-view.jpg](media/26-12-28/37-new-adapter-bolts-fitted-side-view.jpg) | Same bolts from the side. Motor cable zip-tied where it leaves the axle, close to the rotor. |
| 38 | [38-two-pin-plug-wires-broken-off.jpg](media/26-12-28/38-two-pin-plug-wires-broken-off.jpg) | Back of the round 2-pin plug with bits of broken wire still soldered to both pins. Red and black cable on the left. |
| 39 | [39-matching-charger-plug-to-bike-port.jpg](media/26-12-28/39-matching-charger-plug-to-bike-port.jpg) | Broken charger plug pushed into the bike's charge port to match the pins. |
| 40 | [40-charger-plug-soldered.jpg](media/26-12-28/40-charger-plug-soldered.jpg) | Charger's red and black soldered to the 2-pin plug, before insulating. |
