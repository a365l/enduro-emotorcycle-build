# Session 03 - 03/12/26 - Settings Check & Rotor Chamfer
- Phase 3. Following on from Session 02's open issues (runaway throttle, rotor clearance).

## What I did
- Chamfered the rotor edges so that if the adapter and rotor ever touch, it rubs instead of catching a cut-out.
- Turned Assist Roll OFF and Energy feedback to none, then ran 3 throttle bursts on the stand. The motor wound down after each release, with no runaway, and the hum now lasts ~1 s.
- Heard a possible knock at the end of the video. The audio has a transient around 21 s (as the wheel stopped) and a bigger one around 24 s, when the phone was being picked up. Not confirmed as rotor contact - marker test needed.
- Checked the Fardriver Functions settings. Cruise Function was already OFF. Assist Roll Function was ON. Energy feedback is set to EABS medium. Gear power outputs: high 85%, middle 50%, low 50%.

- ⚠️ Later run: after the wheel stopped, the whirring/hum carried on **indefinitely** until I switched the key off, even with Assist Roll OFF and regen none. FL-008 is not fixed.

## Decisions made
- Settings for testing: Cruise OFF, P OFF, Assist Roll OFF, Energy feedback none.

## Related files
- `06-failure-log/failure-log.md` - FL-006 (rotor clearance), FL-007 (runaway throttle)

## Blockers / open questions
- If Cruise was off, what caused the runaway? New suspect: Assist Roll Function (to test).

## Next session
-

## Photo log
| # | File | What it shows |
|---|---|---|
| 01 | [01-rotor-chamfered.jpg](media/26-12-03/01-rotor-chamfered.jpg) | Rotor after chamfering the edges. Check for burrs left by filing. |
| 02 | [02-fardriver-functions-cruise-off-assist-roll-on.png](media/26-12-03/02-fardriver-functions-cruise-off-assist-roll-on.png) | Fardriver Functions page: Cruise OFF, P OFF, RE OFF, Assist Roll ON. |
| 03 | [03-fardriver-base-params-eabs-medium.png](media/26-12-03/03-fardriver-base-params-eabs-medium.png) | Base parameters: Energy feedback = EABS medium; three-speed power/speed settings. |
| 04 | [04-bench-run-3-releases-knock.mov](media/26-12-03/04-bench-run-3-releases-knock.mov) | 3 throttle bursts after the settings change. Each one winds down, with no runaway. Possible knock at the end. |
| 05 | [05-bench-run-spectrogram.png](media/26-12-03/05-bench-run-spectrogram.png) | Spectrogram: three rise/fall motor tones (~5-9 s, 10.5-15.5 s, 16.5-20.5 s), each falling back to quiet. |
| 06 | [06-last-4s-waveform.png](media/26-12-03/06-last-4s-waveform.png) | Last 4 s waveform: biggest spike lines up with the phone being handled. |
