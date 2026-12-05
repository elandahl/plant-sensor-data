# Byrne 417 — does the room change the pulse?

Generated (UTC): `2026-12-05T11:58:11Z`  
plant-sensor-data commit: `62faae2`  
plant-sensor-byrne-integrity commit: `d68a23b`

Pulses: 2871 train, 1896 holdout (Sensors 11 and 12).

## Verdict

The room barely changes the early heat-pulse peak on Sensors 11 and 12. The strongest training-week link to peak height is only |r|≈0.10, a linear room correction explains about 1.8% of peak variance and leaves the normal band at roughly 100% of its raw width. Room humidity fell to about 60% of the training median in the holdout weeks, while peak height stayed near 1.00×. Do not build a room-state correction into the first firmware integrity check; optional host-side monitoring of fast room change is enough.

- Correct on device: **no**
- Optional: flag pulses during unusually fast room change (|30-min drift| high) when reviewing odd shape scores.

## Peak height vs room (training weeks, mean |Spearman r|)

| Room factor | Sensor 11 | Sensor 12 | Mean |
|-------------|-----------|-----------|------|
| Room temperature (°F) | -0.061 | 0.082 | 0.011 |
| Room humidity (%RH) | -0.007 | -0.026 | -0.017 |
| Time of day (Chicago hour) | -0.004 | 0.012 | 0.004 |
| Room change over 30 min (°F) | -0.131 | -0.076 | -0.104 |

## Does correction narrow the normal peak band? (training weeks)

| Sensor | R² | IQR raw (°F) | IQR after correction (°F) | Residual / raw |
|--------|----|--------------|---------------------------|----------------|
| Sensor 11 | 0.016 | 0.1112 | 0.1073 | 0.965 |
| Sensor 12 | 0.021 | 0.0890 | 0.0916 | 1.029 |

## Winter humidity drop vs peak height

| Sensor | Train RH | Holdout RH | RH ratio | Train peak | Holdout peak | Peak ratio |
|--------|----------|------------|----------|------------|--------------|------------|
| Sensor 11 | 42.7 | 26.2 | 0.61 | 1.224 | 1.215 | 0.992 |
| Sensor 12 | 41.3 | 24.2 | 0.59 | 1.103 | 1.117 | 1.013 |

