# Fardriver Tuning Log

Record of parameter changes made via Bluetooth app or PC software.

## Current Configuration

| Parameter | Value | Notes |
|-----------|-------|-------|
| Max phase current | 350 A | App screenshot 29/12/26. Power calc still uses 300 A |
| Max battery current | 100 A | Matches the pack rating |
| Speed mode 1 (slow) | 875 rpm, 25% line, 50% phase | Three-speed switch: blue wire |
| Speed mode 2 (mid) | 1125 rpm, 50% line, 75% phase | Three-speed switch: black wire |
| Speed mode 3 (high) | 900 rpm, 100% line, 100% phase | Three-speed switch: yellow wire |
| Throttle response | 128 accel / 128 decel, Linear | |
| Regen braking | Off (coast) | |
| Anti-theft lock | [On/Off] | |

## Change Log

| Date | Parameter | Old value | New value | Reason |
|------|-----------|-----------|-----------|--------|
| | | | | Autolearn baseline |
| 03/12/26 | Assist Roll | On | Off | Runaway throttle test (FL-007) |
| 03/12/26 | Energy feedback | EABS medium | None | Hum test (FL-008) |

## Autolearn Record

| Date | Motor | Controller | Result |
|------|-------|------------|--------|
| [Phase 2] | QS205 | ND72450 | Success |

## Notes

- Autolearn must be repeated any time the motor or controller is changed
- Parameter changes: connect via Bluetooth app, adjust, write to controller
- PC software allows more advanced tuning than the app
