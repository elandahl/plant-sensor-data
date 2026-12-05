# Byrne 417 — shape score (Workstream H)

Generated (UTC): `2026-12-05T11:11:54Z`
plant-sensor-data commit: `6bd2cc8`
plant-sensor-byrne-integrity commit: `8862596`

Each complete heat pulse is compared to that sensor’s **usual early shape** (median temperature-rise curve over 0–60 s, learned only from the training calendar). The score is RMS difference in °F — smaller means closer to usual.

Blind-safe: templates use `split=train` only; fault day not consulted.

## Templates (train)

| Sensor | Train pulses in template | Template peak rise (°F) | Time of template peak (s) |
|--------|--------------------------|-------------------------|---------------------------|
| Sensor 10 | 1435 | 0.052 | 51.0 |
| Sensor 11 | 1435 | 1.207 | 6.5 |
| Sensor 12 | 1436 | 1.079 | 7.5 |

## Score summary (RMS to train template, °F)

| Sensor | n scored | Train median RMS | Train p95 RMS | Holdout median RMS | Holdout p95 RMS |
|--------|----------|------------------|---------------|--------------------|------------------|
| Sensor 10 | 2479 | 0.0236 | 0.0455 | 0.0235 | 0.0499 |
| Sensor 11 | 2479 | 0.0397 | 0.1183 | 0.0365 | 0.1069 |
| Sensor 12 | 2480 | 0.0415 | 0.1193 | 0.0426 | 0.1133 |

## Notes

- Sensor 10’s template peak is tiny; high relative RMS is expected and not very informative until coupling is fixed.
- A slow rise in RMS may mean aging or season; a sudden step is more like a disturbance. Thresholds for alarms are not frozen in this step.

