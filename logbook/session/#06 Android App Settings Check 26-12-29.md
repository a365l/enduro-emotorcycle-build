# Session 06 - 29/12/26 - Android App Settings Check
- Time: in progress. App screenshots taken at 15:17. Start and finish still to add.
- Phase 3, getting the settings and brakes ready for a first ride

## What I did
- Moved to an Android phone, so I'm using a different app for the Fardriver. Took screenshots of every tuning page (photos 01-07) to check nothing changed.
- Compared them with my 03/12 screenshots (Session 03, photo 03). Speed limits match: high 30% = 900 rpm, mid 37% = 1125 rpm, low 29% = 875 rpm (the new app shows rpm out of 3000). Mid gear line current is still 50%.
- Regen is off (electronic braking off, mode on coast). It was on EABS medium in the 03/12 screenshot, and I turned it off later that day, so that change has saved.
- Throttle reads 0 at 0.84 V with my hand off it. Same as the 15/08 baseline (0.83-0.85 V).
- 16:14: started on the front brake bleed. Caliper off its mount with the hose still connected, yellow bleed block in, zip-tied to the frame (photo 08). Not opened yet.
- 16:27: funnel is on the lever (photo 09) and I've started on the caliper end (photo 10). I've always had the same problem here: no matter how hard I push the syringe, nothing comes out, it's just resistance. Cause not found yet.
- 16:35: got the oil moving this time. Half filled the syringe and all of it went in through the caliper, up to the funnel (photos 11-12). The stopper was in the funnel when it wouldn't push, which might be why, not confirmed. Closed the nipple. Not finished yet, still to drain down and check the lever feel.
- 16:39: checked the lever feel and I'm happy with it (photo 13). Turned out I'd squeezed the wrong lever. The one I'm bleeding isn't done yet.
- 16:47: going again on the front. Air came out of the nipple when I put the tube on. Syringe held upright this time so the air sits at the plunger end (photo 14).
- 17:18: getting ready to pump the tyres up with a 12 V pump off the car. Rear sidewall says tube type, 4PR, 49P, max load 185 kg at 225 kPa cold (photo 15), which is about 32.6 psi. Target 25 psi. Pressure reached not recorded yet.
- 17:24: read the front sidewall: 26x4.0 (98-559), 100/90-22, 24B, part code looks like K1151E (photo 16). 24B is a load index of about 85 kg and a speed rating of 50 km/h, so the front tyre isn't rated for what this bike can do. No max pressure visible in the photo.
- 18:26: app diagnostics with the wheel stopped (photo 17). Throttle 0.84 V reads 0, 0 A on both phases and the battery line, 81.0 V, MOS 37 C, motor 36 C, gear shows Drive 2. It's a snapshot at rest, so it doesn't close FL-007 or FL-008.
- 18:50: the app's activity page shows 3 trips, 1.2 miles and 20 min in total, with the pack at 79.3 V (photo 18). It was 81.0 V at 18:26. Ride notes are below.

## First ride on this setup
- She did good. At first it seemed mediocre and felt exactly the same as the old controller. Then I found the tuning menu and saw I was in medium gear (there's no gear switch fitted), so I put it up to 350 phase amps from 290 and the throttle response onto the most responsive. Then it definitely started to get going.
- Still a bit janky. The fat front wheel feels floaty and weird, and the forks are really cheap aluminium ones.
- The headset wobbles, and the front end feels kind of hollow.
- Think I felt the pegs shifting slightly. Can't move them by hand.
- The throttle never ran away. I was very scared of it, but it never kept going after I let go.
- The hum was barely there. I could feel it sometimes. No current reading taken while it did it.
- The headlight is essentially useless because it's pointing up. The mount broke on my old build, so it's zip tied.
- Brake feel and temperatures on the ride not written down yet.

## Settings on 29/12/26
| Setting | Value |
|---|---|
| High gear | 900 rpm, 100 A line, 350 A phase |
| Mid gear | 1125 rpm, 50% line, 75% phase |
| Low gear | 875 rpm, 25% line, 50% phase |
| Speed limiter / reverse | 875 rpm / 100 rpm |
| Throttle accel / decel / release | 128 / 128 / 0 |
| Accel and release response | 8 |
| Throttle profile | Linear |
| Regen normal / max | 12 A / 40 A (electronic braking off, coast mode) |
| Full-battery point | 1250 (about 87.9 V) |
| Boost | 100 A line, 350 A phase, duration 45, release delay 90 |
| Field weakening | Profile 2 (Slow), response 0 (strongest), gain 50, deep mode off |

## Decisions made
-

## Related files
- `#03 2h15 Settings Check & Rotor Chamfer 26-12-03.md` (last settings check)
- `../../05-testing/fardriver-tuning/README.md` (current settings)
- `../../06-failure-log/failure-log.md` (FL-004 to FL-008)

## Blockers / open questions
- **Pegs may have shifted on the ride.** They're only held by friction. Mark them, check the torque and retest. Not confirmed yet.
- **Headset is loose.** Adjust it and check the bearings before riding again, then see how much of the floaty feeling is left.
- Phase current reads 350 A. My power calc says 300 A, and there's no older screenshot of the amps to compare with. Not sure when it changed.
- Mid gear has a higher speed limit (1125 rpm) than high gear (900 rpm).
- Field weakening is on Slow, and the app warns that Slow can cause overcurrent. No older screenshot to compare.
- These pages don't show Cruise, P or Assist Roll. Need a screenshot of those in the new app.
- The 0.84 V is at rest only. FL-007 (runaway) and FL-008 (hum) are still open until the throttle wiggle test and a recorded retest.

## Next session
- Front tyre is only rated to 50 km/h (B). Limit the speed to suit, or get a proper motorcycle front tyre.
- Planned: bleed the brakes. Record what I used, how much air came out, and lever feel before and after.

## Photo log
| # | File | What it shows |
|---|---|---|
| 01 | [01-app-gears.jpg](media/26-12-29/01-app-gears.jpg) | Speed, line and phase current for each gear, speed limiter and reverse. |
| 02 | [02-app-power-curve.jpg](media/26-12-29/02-app-power-curve.jpg) | Motor current limit against rpm: 100% up to 250 rpm, about 50% around 1125, 0% from 1625. |
| 03 | [03-app-response.jpg](media/26-12-29/03-app-response.jpg) | Throttle response settings. |
| 04 | [04-app-regen.jpg](media/26-12-29/04-app-regen.jpg) | Regen settings: electronic braking off, coast mode. |
| 05 | [05-app-regen-curve.jpg](media/26-12-29/05-app-regen-curve.jpg) | Regen strength against rpm: 25% up to 1375, then down to 0%. |
| 06 | [06-app-boost.jpg](media/26-12-29/06-app-boost.jpg) | Boost settings, same current limits as high gear. |
| 07 | [07-app-field-weakening.jpg](media/26-12-29/07-app-field-weakening.jpg) | Field weakening: Slow, strongest response, gain 50, deep mode off. |
| 08 | [08-front-caliper-off-bleed-block-in.jpg](media/26-12-29/08-front-caliper-off-bleed-block-in.jpg) | Front caliper zip-tied to the frame next to the front tyre, bleed block in, rubber cap still on the bleed nipple. The hose loops up and back down. |
| 09 | [09-bleed-funnel-on-front-lever.jpg](media/26-12-29/09-bleed-funnel-on-front-lever.jpg) | Bleed funnel on the front lever with some oil in it and the white stopper rod still in the funnel. |
| 10 | [10-syringe-and-front-caliper-on-tyre.jpg](media/26-12-29/10-syringe-and-front-caliper-on-tyre.jpg) | Syringe and tube in my hand. Caliper now zip-tied to the front tyre with the bleed block in, small spanner on the floor. |
| 11 | [11-funnel-with-oil-after-push.jpg](media/26-12-29/11-funnel-with-oil-after-push.jpg) | Funnel after the push: more oil in it than photo 09, pinkish with darker streaks. Stopper back in. |
| 12 | [12-syringe-empty-on-caliper.jpg](media/26-12-29/12-syringe-empty-on-caliper.jpg) | Syringe still connected to the front caliper, pushed right in. |
| 13 | [13-brake-lever-squeeze-check.jpg](media/26-12-29/13-brake-lever-squeeze-check.jpg) | Hand on a brake lever by the mirror. No bleed funnel or switch pod on this side. |
| 14 | [14-syringe-upright-second-push.jpg](media/26-12-29/14-syringe-upright-second-push.jpg) | Syringe of oil connected to the front caliper, tube end at the bottom. Caliper looks wet with oil. |
| 15 | [15-rear-tyre-sidewall-rating.jpg](media/26-12-29/15-rear-tyre-sidewall-rating.jpg) | Rear tyre sidewall: tube type, 4PR, 49P, max load 185 kg at 225 kPa cold. |
| 16 | [16-front-tyre-sidewall.jpg](media/26-12-29/16-front-tyre-sidewall.jpg) | Front tyre sidewall: 26x4.0, 98-559, 100/90-22, 24B. |
| 17 | [17-app-diagnostics-at-rest.jpg](media/26-12-29/17-app-diagnostics-at-rest.jpg) | App diagnostics page at rest: 0 A, 0 rpm, 81.0 V, throttle 0.84 V, MOS 37 C, motor 36 C, Drive 2. |
| 18 | [18-app-activity-total.jpg](media/26-12-29/18-app-activity-total.jpg) | App activity totals: 3 trips, 1.2 miles, 20 min, battery 78% at 79.3 V. |
