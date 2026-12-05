# Byrne 417 — humidity channel (Workstream F)

Generated (UTC): `2026-12-05T11:12:03Z`  
plant-sensor-data commit: `6bd2cc8`  
plant-sensor-byrne-integrity commit: `8862596`

Each heat pulse should lower relative humidity (RH) by exactly as much as warming
predicts if the air's water content stays fixed. The **consistency ratio** is
measured RH change ÷ predicted RH change (1.0 = perfect agreement), using the same
chip's temperature reading for the prediction.

## Typical humidity response (median, steady weeks)

| Sensor | Split | Room RH (%) | Early RH rise (%RH) | Deepest RH dip (%RH) | Time of dip (s) | Consistency 40–80 s | Consistency 120–240 s |
|--------|-------|-------------|---------------------|----------------------|-----------------|---------------------|-----------------------|
| Sensor 10 | settling | 57.9 | +0.152 | -0.710 | 54 | 0.82 | 1.00 |
| Sensor 10 | train | 43.2 | +0.030 | -0.141 | 52 | 1.01 | 0.18 |
| Sensor 10 | holdout | 27.9 | +0.033 | -0.104 | 49 | 0.78 | 0.29 |
| Sensor 11 | settling | 57.3 | +0.157 | -0.634 | 55 | 0.86 | 1.02 |
| Sensor 11 | train | 42.7 | +0.296 | -0.606 | 54 | 0.70 | 1.00 |
| Sensor 11 | holdout | 26.2 | +0.253 | -0.353 | 70 | 0.59 | 0.98 |
| Sensor 12 | settling | 57.0 | +0.196 | -0.741 | 56 | 0.83 | 0.99 |
| Sensor 12 | train | 41.3 | +0.308 | -0.620 | 52 | 0.76 | 1.01 |
| Sensor 12 | holdout | 24.2 | +0.265 | -0.415 | 50 | 0.83 | 1.04 |

## Stability over the steady weeks (16 Oct – 4 Dec)

Spread = interquartile range ÷ median (smaller is steadier).

| Sensor | Raw dip spread | Consistency 40–80 s spread | Consistency 120–240 s spread | Raw dip vs room RH corr | Consistency vs room RH corr | Consistency 120–240 s vs peak rise corr |
|--------|----------------|----------------------------|------------------------------|-------------------------|-----------------------------|-----------------------------------------|
| Sensor 10 | 0.61 | 0.92 | 4.87 | -0.25 | +0.00 | +0.05 |
| Sensor 11 | 0.58 | 0.34 | 0.29 | -0.86 | +0.04 | +0.03 |
| Sensor 12 | 0.47 | 0.19 | 0.32 | -0.90 | -0.06 | +0.02 |

## Odd temperature pulses (shape mismatch ≥ 0.15 °F)

- Sensor 10: 7 odd pulses; consistency 40–80 s 0.58 (odd) vs 0.98 (normal); 120–240 s 0.78 vs 0.22
- Sensor 11: 53 odd pulses; consistency 40–80 s 0.77 (odd) vs 0.66 (normal); 120–240 s 0.94 vs 0.99
- Sensor 12: 53 odd pulses; consistency 40–80 s 0.86 (odd) vs 0.78 (normal); 120–240 s 1.12 vs 1.02

## Side finding: sensor self-heating during fast sampling

Sampling slows from every 0.5 s to every 10 s at 60 s. A temperature drop at that
moment beyond the normal cool-down trend means the fast burst itself warms the sensor.

| Sensor | Drop 60→70 s (°F) | Expected from cool-down trend (°F) | Excess drop (°F) |
|--------|-------------------|------------------------------------|------------------|
| Sensor 10 | 0.060 | 0.002 | 0.057 |
| Sensor 11 | 0.053 | 0.025 | 0.027 |
| Sensor 12 | 0.058 | 0.028 | 0.030 |

