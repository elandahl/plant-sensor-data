# Byrne 417 — which simple numbers matter

Generated (UTC): `2026-12-05T11:30:31Z`  
plant-sensor-data commit: `89b5c29`  
plant-sensor-byrne-integrity commit: `69c105f`

Pulses: 2871 train, 1896 holdout (Sensors 11 and 12, settled weeks).

## Verdict

Firmware should compute and report peak temperature rise, time to peak, and a humidity-agreement ratio (measured ÷ predicted drop over ~2–4 minutes). Humidity response speed is a useful optional diagnostic. Skip raw humidity dip, total warmth, and cool-down for on-device fields; keep shape mismatch offline for now.

### Report on the device

- **Peak height (°F)** — Steadiest temperature number; primary integrity channel; cheap.
- **Time to peak (s)** — Fairly steady and mostly independent of peak height; cheap timing check.
- **Humidity agreement, 2–4 min** — Almost independent of peak; stable across dry season; chip self-check.

### Optional

- **Humidity speed, 40–80 s** — Independent of peak; catches gradual humidity slowdown; noisier than agreement.

### Skip for on-device fields (for now)

- **Total warmth, 0–60 s (°F·s)** — Very steady but redundant with peak height (|r|≈0.8).
- **Cool-down drop, peak to 60 s (°F)** — Mostly the same information as peak height (|r|≈0.8).
- **Cool-down rate, 20–60 s (°F/s)** — Partly independent but noisier; not worth a dedicated field yet.
- **Humidity dip (%RH)** — Shrinks with drier air (holdout≈0.6× train); do not report raw.
- **Shape mismatch (°F)** — Useful offline; needs a stored template and is high relative scatter. Peak + time-to-peak cover the first firmware cut.

## Steadiness on training weeks (IQR ÷ |median|; smaller is steadier)

| Feature | Sensor 11 | Sensor 12 | Mean |
|---------|-----------|-----------|------|
| Total warmth, 0–60 s (°F·s) | 0.075 | 0.089 | 0.082 |
| Peak height (°F) | 0.091 | 0.081 | 0.086 |
| Cool-down drop, peak to 60 s (°F) | 0.133 | 0.128 | 0.130 |
| Cool-down rate, 20–60 s (°F/s) | 0.150 | 0.166 | 0.158 |
| Time to peak (s) | 0.143 | 0.188 | 0.165 |
| Humidity speed, 40–80 s | 0.271 | 0.173 | 0.222 |
| Humidity agreement, 2–4 min | 0.287 | 0.313 | 0.300 |
| Humidity dip (%RH) | 0.396 | 0.347 | 0.371 |
| Shape mismatch (°F) | 0.696 | 0.765 | 0.730 |

## Independence from peak height (training weeks)

| Feature | Mean |Spearman r| vs peak | Leftover variance fraction |
|---------|-----------------------------|----------------------------|
| Time to peak (s) | 0.18 | 0.90 |
| Cool-down drop, peak to 60 s (°F) | 0.78 | 0.33 |
| Cool-down rate, 20–60 s (°F/s) | 0.43 | 0.78 |
| Total warmth, 0–60 s (°F·s) | 0.79 | 0.31 |
| Shape mismatch (°F) | 0.17 | 0.69 |
| Humidity dip (%RH) | 0.12 | 0.99 |
| Humidity agreement, 2–4 min | 0.04 | 1.00 |
| Humidity speed, 40–80 s | 0.06 | 0.99 |

## Season check (holdout median ÷ train median; ≈1 is good)

| Feature | Sensor 11 | Sensor 12 | Mean |
|---------|-----------|-----------|------|
| Peak height (°F) | 0.992 | 1.013 | 1.003 |
| Time to peak (s) | 1.000 | 1.000 | 1.000 |
| Cool-down drop, peak to 60 s (°F) | 0.991 | 1.031 | 1.011 |
| Cool-down rate, 20–60 s (°F/s) | 0.960 | 1.009 | 0.985 |
| Total warmth, 0–60 s (°F·s) | 0.983 | 0.998 | 0.990 |
| Shape mismatch (°F) | 0.921 | 1.027 | 0.974 |
| Humidity dip (%RH) | 0.583 | 0.670 | 0.626 |
| Humidity agreement, 2–4 min | 0.977 | 1.032 | 1.005 |
| Humidity speed, 40–80 s | 0.844 | 1.086 | 0.965 |

