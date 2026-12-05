# plant-sensor-data

Immutable **raw and derived datasets** for plant-sensor campaigns (Byrne, The Plant, Korea, …).

This repo is **data only**. Firmware and host software live in [`elandahl/plant-sensor-server`](https://github.com/elandahl/plant-sensor-server). Analysis and thesis writing for the Byrne heater-integrity campaign live in [`elandahl/plant-sensor-byrne-integrity`](https://github.com/elandahl/plant-sensor-byrne-integrity).

## Layout

```text
byrne417/
  impulse-staircase-2026q4/
    raw/                 # daily CSVs from the lab Pi
    ancillary/           # pre-staircase excerpts, README notes
    derived/             # (optional) cleaned indexes — add in later commits
    CHECKSUMS.sha256
    CITATION.md
```

## Integrity

Verify after clone:

```bash
cd byrne417/impulse-staircase-2026q4/raw
shasum -a 256 -c ../CHECKSUMS.sha256
```

## Rollback / provenance

Raw Byrne Q4 files were first committed on `plant-sensor-server` at tag **`pre-byrne-campaign-split`** (`5789fdb`), then mirrored here. Prefer this repo as the canonical archive going forward.
