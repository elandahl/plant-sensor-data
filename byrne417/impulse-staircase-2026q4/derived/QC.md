# Byrne 417 impulse hygiene — QC note

Generated (UTC): `2026-12-05T11:11:39Z`
plant-sensor-data commit: `6bd2cc8547a4`

## Row accounting

| Stage | Rows |
|-------|------|
| Raw (all daily CSVs) | 1,494,061 |
| Firmware `pico-sensors-0.97` | 1,487,786 |
| Other firmware (excluded) | 6,275 |
| Server days Oct 12–13 (any fw, informational) | 12,230 |
| Dropped missing `temperature_F` | 597 |
| Dropped missing impulse tags | 0 |
| After missing-field drops | 1,487,189 |
| Within-cycle duplicate extras removed | 0 |
| Clean `0.97` samples (pre index filter) | 1,487,189 |

## Impulse index

- Cycles keyed by `cycle_uid` (firmware `impulse_id` restarts after reboots).
- Commissioning impulses dropped (start on Oct 12–13): **31**
- Science cycles: **7,444**
- Complete (baseline≥5 & tmax≥1800 s): **7,438**

### Per-node complete impulses

| node_id | n_complete | median peak ΔT °F | median t_peak s | median |30-min drift| °F | peak CV |
|---------|------------|-------------------|-----------------|---------------------------|---------|
| Byrne417_10 | 2479 | 0.076 | 15.0 | 0.187 | 1.327 |
| Byrne417_11 | 2479 | 1.216 | 7.0 | 0.165 | 0.143 |
| Byrne417_12 | 2480 | 1.105 | 8.0 | 0.182 | 0.115 |

### Splits (blind-safe)

- Settling (excluded from templates/thresholds): `2026-10-14` → `2026-10-15` (288 impulses)
- Train: `2026-10-16` → `2026-11-14` (4309 impulses)
- Holdout: `2026-11-15` → `2026-12-04` (2847 impulses)
- Policy: Timestamp held out until detectors and thresholds are frozen. These calendar splits were chosen without consulting the fault time.

## Notes

- Early peak = max (T − baseline_mean) for `impulse_t_s ∈ [0, 20]`.
- `peak_dRH` = most-negative early ΔRH vs baseline RH (heater-locked humidity dip).
- Do not score integrity on `drift_30min_F`; it is a room-climate diagnostic.
- Oct 12–13 are excluded from the science index (firmware and calendar); raw/ still holds commissioning CSVs.
