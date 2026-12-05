# Byrne 417 — shape score (Workstream H)

Generated (UTC): `2026-12-05T10:34:34Z`
plant-sensor-data commit: `11f94ac`
plant-sensor-byrne-integrity commit: `f34fe7c`

Each complete heat pulse is compared to that sensor’s **usual early shape** (median temperature-rise curve over 0–60 s, learned only from the training calendar). The score is RMS difference in °F — smaller means closer to usual.

Blind-safe: templates use `split=train` only; fault day not consulted.

## Templates (train)

| Sensor | Train pulses in template | Template peak rise (°F) | Time of template peak (s) |
|--------|--------------------------|-------------------------|---------------------------|
| Sensor 10 | 1531 | 0.054 | 51.0 |
| Sensor 11 | 1531 | 1.201 | 6.5 |
| Sensor 12 | 1532 | 1.073 | 8.5 |

## Score summary (RMS to train template, °F)

| Sensor | n scored | Train median RMS | Train p95 RMS | Holdout median RMS | Holdout p95 RMS |
|--------|----------|------------------|---------------|--------------------|------------------|
| Sensor 10 | 2479 | 0.0240 | 0.2473 | 0.0233 | 0.0509 |
| Sensor 11 | 2479 | 0.0420 | 0.3524 | 0.0362 | 0.1036 |
| Sensor 12 | 2480 | 0.0441 | 0.2127 | 0.0441 | 0.1097 |

## Notes

- Sensor 10’s template peak is tiny; high relative RMS is expected and not very informative until coupling is fixed.
- A slow rise in RMS may mean aging or season; a sudden step is more like a disturbance. Thresholds for alarms are not frozen in this step.

