# Byrne 417 — protocol assessment (Workstream A)

Generated (UTC): `2026-12-05T10:21:38Z`
plant-sensor-data commit: `b75e79f`
plant-sensor-byrne-integrity commit: `f64fcfa`

Blind-safe: train/holdout calendar from `calendar_splits.json`; fault timestamp not consulted.

## Summary verdict

Protocol works on Sensors 11 and 12. Sensor 10 must be re-coupled before it can participate in integrity detection. Room hostility is real (~0.17–0.19 °F median |30-min drift|; multi-degree daily swing) so short-window / heater-locked metrics are required.

### Keep

- Staircase cadence (~30 min) and early-window peak (~7–8 s on Sensors 11/12) are stable enough for Phase-1 protocol assessment.
- Acquisition uptime is excellent: complete fraction 0.9992, 52/52 science days covered.
- Sensors 11 and 12 couple well (median peak ≫ 30-minute room drift); use them as primary integrity channels.
- Strong common-mode between Sensors 11 and 12 (slot baseline corr 0.998) — useful for HVAC rejection, not for all-node physical events.
- Peak CV on Sensors 11/12 is ~11–14% — sets a realistic detection floor before PRBS.

### Change before PRBS

- Sensor 10 coupling is too weak for integrity scoring (median peak 0.0759 °F vs median |30-min room drift| 0.1874 °F; peak/drift=0.405). Fix placement or heater contact before PRBS / field scoring.
- Do not score integrity on full 30-minute ΔT-to-baseline; room drift dominates that window on all nodes.
- integrity_json is unused for thermal integrity (sensor-discovery placeholder only). Bake-off should define which fields firmware will populate.

## Per-node coupling

| Sensor | n | mean peak rise (°F) | std (°F) | median peak rise (°F) | median t_peak (s) | peak CV | median |30-min room drift| (°F) | peak / drift | usable? |
|--------|---|--------------------|----------|----------------------|-------------------|---------|--------------------------------|--------------|---------|
| Sensor 10 | 2479 | 0.093 | 0.101 | 0.076 | 15.0 | 1.327 | 0.187 | 0.41 | no |
| Sensor 11 | 2479 | 1.184 | 0.174 | 1.216 | 7.0 | 0.143 | 0.165 | 7.38 | yes |
| Sensor 12 | 2480 | 1.081 | 0.128 | 1.105 | 8.0 | 0.115 | 0.182 | 6.06 | yes |

## Uptime and completeness

- Science days: **52**; days with ≥1 cycle: **52**
- Complete-cycle fraction: **0.9992**
- Incomplete cycles: **6**
- Missing calendar days: none

| Sensor | median cycles/day | median complete/day | min–max cycles/day |
|--------|------------------|---------------------|--------------------|
| Sensor 10 | 48.0 | 48.0 | 38–48 |
| Sensor 11 | 48.0 | 48.0 | 38–48 |
| Sensor 12 | 48.0 | 48.0 | 38–48 |

## Noise floor vs room hostility

AHT20 quantization scale (approx.): **0.018 °F**. Baseline std below is sample std over the five pre-heater points.

| Sensor | median baseline std (°F) | median daily baseline range (°F) |
|--------|--------------------------|----------------------------------|
| Sensor 10 | 0.0198 | 6.13 |
| Sensor 11 | 0.0165 | 5.51 |
| Sensor 12 | 0.0163 | 5.89 |

## Cross-node common-mode

Matched 30-minute slots with all three nodes: **2472**.

| Pair | daily baseline corr | slot baseline corr | slot drift corr |
|------|--------------------|--------------------|-----------------|
| 10 vs 11 | 0.999 | 0.999 | 0.889 |
| 10 vs 12 | 0.999 | 0.998 | 0.907 |
| 11 vs 12 | 0.999 | 0.998 | 0.946 |

_High common-mode means peer residuals reject shared HVAC/room drift, but fail for an all-node physical disturbance._

## Failure modes

- **Weak Sensor 10:** peak/drift = 0.41 (threshold for usable: peak > 2× drift).
- **integrity_json:** Every science row carries integrity_json, but all are mode=sensor-discovery, state=green, score=1.0. Heater-pulse integrity scoring is not yet written into this field.
- **Room hostility:** multi-degree daily baseline swing; short early window required for integrity features.

## Splits (unchanged)

- Train: `2026-10-14` → `2026-11-14` (4594 complete impulses)
- Holdout: `2026-11-15` → `2026-12-04` (2844 complete impulses)

