# Session 03 - 03/12/26 - Settings Check & Rotor Chamfer
- Time: about 17:10 to 19:25, so roughly 2 h 15 min. Worked out from when I saved the photos and notes, so it could be a bit longer.
- Phase 3. Following on from Session 02's open issues (runaway throttle, rotor clearance).

## What I did
- Chamfered the rotor edges so that if the adapter and rotor ever touch, it rubs instead of catching a cut-out.
- Turned Assist Roll OFF and Energy feedback to none, then ran 3 throttle bursts on the stand. The motor wound down after each release, with no runaway, and the hum now lasts ~1 s.
- Heard a possible knock at the end of the video. The audio has a transient around 21 s (as the wheel stopped) and a bigger one around 24 s, when the phone was being picked up. Not confirmed as rotor contact - marker test needed.
- Checked the Fardriver Functions settings. Cruise Function was already OFF. Assist Roll Function was ON. Energy feedback is set to EABS medium. Gear power outputs: high 85%, middle 50%, low 50%.

- ⚠️ Later run: after the wheel stopped, the whirring/hum carried on **indefinitely** until I switched the key off, even with Assist Roll OFF and regen none. FL-008 is not fixed.

- Filmed 6 runs aimed at the caliper. Run 4 ends with a sharp knock at 15.70 s. That's exactly when the wheel stops, and the whole frame jolts in the same instant (frames 09). This fits the stop-jolt (wheel momentum released into the hanging bike), but rotor contact isn't ruled out. Marker test needed.

## Decisions made
- Settings for testing: Cruise OFF, P OFF, Assist Roll OFF, Energy feedback none.

## Related files
- `06-failure-log/failure-log.md` - FL-006 (rotor clearance), FL-007 (runaway throttle)

## Blockers / open questions
- If Cruise was off, what caused the runaway? New suspect: Assist Roll Function (to test).

## Next session
-

## DC-DC continuity check
Continuity check with the converter unpowered and disconnected. Only In- to Out- beeped, which means a shared ground. No beep on In+ to In-, In+ to Out+ or Out+ to Out-, so no dead short. That only proves it isn't shorted while it's off. Next is the fused no-load power test when the fuses arrive (expect 12-14 V; ~70 V means scrap it). See FL-010.

## Pegs instead of pedals (started)
I want moto pegs instead of pedals. The method I'm copying is from a TikTok (@ebikes_ireland26). Reference screenshots are in media/26-12-03/reference-pegs-tiktok/ and are someone else's work, not evidence from my bike. Stack: bolt head, round washer, peg, square washer, BB shell, square washer, peg, round washer, nut. Nothing but clamp friction stops the pegs rotating, so this needs checking. Correction: the cranks are still on. The chrome part in photos 10 and 11 is the crank arm with the pedal on it. The BB threads stick out past the frame shell on each side (photo 11). Bore roughly 40 mm; first width reading of 10-12 cm probably included the protruding threads. Second reading, face to face on the frame: about 13-14 cm. This is wider than the first reading (10-12 cm, which I thought included the threads), so the two don't agree. Measured with a tape across the frame at BB height (photos 12-14): about 133 mm. The hook was on the outside of the frame plate, so this is frame width at the BB. Confirm it matches the shell faces when the BB is out. Bolt length depends on the thickness of the peg mounts.

Peg parts chosen:
- Pegs: Aputoxz CNC wide pegs (Harley style). The adapter bolts on along the peg, so with it removed the M8 bolt goes through the end of the peg and the peg sticks out sideways. Amazon, £26.99.
- Bolt: M8 x 200 part-threaded, BZP, grade 8.8 (8.8 stamped on the heads), 5 pack, eBay, £14.99. Rejected A2 stainless because it's weaker (less clamp force), and the joint relies only on friction.
- Inner washers: M8 50 x 50 x 3 mm square plate washers, zinc carbon steel, pack of 15, Amazon, £13.99. These cover the ~40 mm BB bore.
- Outer washers: M8 x 25 mm, A4 stainless, 6 pack, eBay, £2.38.
- Already have: crank puller, Loctite. Dad has M8 nuts.
- Cranks off with the puller (photo 15). Square taper spindle, splined BB cup. Test-fitting my splined BB tool (photo 16).
- BB cartridge out (photo 17), unscrewed from the chainring side. Marked "L 120 R, BC1.37" x 24T, 167mm": 120 mm shell, BSA thread, 167 mm spindle. So the shell is 120 mm, not the ~133 mm I measured with the tape (I was measuring across the frame plates). This changes the bolt: on the M8 x 200 the thread only starts ~172 mm from the head, so the clamp stack (~150-170 mm) would need packing. Changed the order to M8 x 190 before paying. It works with peg end blocks of 16-25 mm each, and if they're thinner I pack it out with spare square washers. Too long can be fixed, too short can't.
- Ready-made BB peg kits (EBM, Golden Motor) only fit 68-73 mm shells, so they won't fit mine.
- Risk: the bolt only has about 28 mm of thread. If the clamp stack is under ~172 mm, the nut runs out of thread, so pack it out with spare square washers. Check on the bench before fitting. Plan: M8 x 200 grade 8.8 bolt, cut to length after test fitting. Still need: and whether the square washers clear the bash plate.

## Photo log
| # | File | What it shows |
|---|---|---|
| 01 | [01-rotor-chamfered.jpg](media/26-12-03/01-rotor-chamfered.jpg) | Rotor after chamfering the edges. Check for burrs left by filing. |
| 02 | [02-fardriver-functions-cruise-off-assist-roll-on.png](media/26-12-03/02-fardriver-functions-cruise-off-assist-roll-on.png) | Fardriver Functions page: Cruise OFF, P OFF, RE OFF, Assist Roll ON. |
| 03 | [03-fardriver-base-params-eabs-medium.png](media/26-12-03/03-fardriver-base-params-eabs-medium.png) | Base parameters: Energy feedback = EABS medium; three-speed power/speed settings. |
| 04 | [04-bench-run-3-releases-knock.mov](media/26-12-03/04-bench-run-3-releases-knock.mov) | 3 throttle bursts after the settings change. Each one winds down, with no runaway. Possible knock at the end. |
| 05 | [05-bench-run-spectrogram.png](media/26-12-03/05-bench-run-spectrogram.png) | Spectrogram: three rise/fall motor tones (~5-9 s, 10.5-15.5 s, 16.5-20.5 s), each falling back to quiet. |
| 06 | [06-last-4s-waveform.png](media/26-12-03/06-last-4s-waveform.png) | Last 4 s waveform: biggest spike lines up with the phone being handled. |
| 07 | [07-six-runs-caliper-view.mov](media/26-12-03/07-six-runs-caliper-view.mov) | 6 runs filmed at the caliper. |
| 08 | [08-six-runs-spectrogram.png](media/26-12-03/08-six-runs-spectrogram.png) | Spectrogram: 6 bursts; a broadband spike at the end of run 4 (~15.7 s); a low steady hum ~25-28.5 s. |
| 09 | [09-run4-stop-frames-14.9-16.1s.jpg](media/26-12-03/09-run4-stop-frames-14.9-16.1s.jpg) | Frames every 0.1 s around the knock: wheel stops and the whole image jolts at the same moment. |
| 10 | [10-bb-cranks-off-socket-on-bb.jpg](media/26-12-03/10-bb-cranks-off-socket-on-bb.jpg) | Chrome crank arm on the BB, bash plate just below the shell. Start of the peg conversion. |
| 11 | [11-bb-threads-protruding-crank-on.jpg](media/26-12-03/11-bb-threads-protruding-crank-on.jpg) | BB threads sticking out past the frame shell, crank arm and pedal still on. Measure the shell faces, not the threads. |
| 12 | [12-bb-width-tape-side-view.jpg](media/26-12-03/12-bb-width-tape-side-view.jpg) | Tape across the frame at BB height, from the left side. |
| 13 | [13-bb-width-tape-rear-view.jpg](media/26-12-03/13-bb-width-tape-rear-view.jpg) | Same measurement from behind: tape across the frame, about 13.3 cm. |
| 14 | [14-tape-reading-133mm.jpg](media/26-12-03/14-tape-reading-133mm.jpg) | Tape reading close up: about 133 mm (5.25 in). |
| 15 | [15-cranks-off-bb-cup-spindle.jpg](media/26-12-03/15-cranks-off-bb-cup-spindle.jpg) | Cranks off: square-taper spindle and BB cup, crank arm and spacer on the floor. |
| 16 | [16-splined-bb-tool-test-fit.jpg](media/26-12-03/16-splined-bb-tool-test-fit.jpg) | Splined BB removal tool held up to the cup before trying it. |
| 17 | [17-bb-cartridge-out-120mm-bsa.jpg](media/26-12-03/17-bb-cartridge-out-120mm-bsa.jpg) | BB cartridge removed. Marking: 120 mm shell, BC 1.37" x 24T (BSA), 167 mm spindle. |
| 18 | [18-empty-bb-shell-and-cartridge.jpg](media/26-12-03/18-empty-bb-shell-and-cartridge.jpg) | Empty BB shell with its threads showing, next to the removed cartridge. The whole cartridge came out from one side. |
| 19 | [19-spare-washer-seated-in-bb-shell-mouth.jpg](media/26-12-03/19-spare-washer-seated-in-bb-shell-mouth.jpg) | A spare washer sits snugly in the mouth of the BB shell without falling through. The shell bore opening is about the same size as the washer. |
| 20 | [20-spare-washer-measured-approx-38-40mm.jpg](media/26-12-03/20-spare-washer-measured-approx-38-40mm.jpg) | That washer against a tape: about 38-40 mm across. So the shell opening is roughly 40 mm, which agrees with my earlier rough reading. The 50 mm square washers will cover it with ~5 mm of face either side. |
