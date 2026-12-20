# Individualized mental fatigue does not impact neuromuscular function and exercise performance

## Overview

BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: raw`, SNIRF) conversion of the public Zenodo fNIRS dataset *"Individualized mental fatigue does not impact neuromuscular function and exercise performance"* (`doi:10.5281/zenodo.6940180`, Version 1, `CC-BY-4.0`; Holgado, Jolidon, Borragàn, Sanabria, & Place, 2023; preprint `doi:10.51224/srxiv.260`).

- **Subjects:** 22 participants (`sub-01`..`sub-22`)
- **Recordings:** 45 continuous fNIRS SNIRF recordings (`task-mentalfatigue`)
- **Channels:** 6 NIRS channels per recording (`*_channels.tsv`)
- **Sampling rate:** 10 Hz (`*_nirs.json`)

## Ethics

Verbatim institutional ethics approval from the source study:

> The study was approved by the Cantonal Commission for Ethics in Human Research in Vaud, Switzerland (project number 2022-00442).

## Source and License

- **Source DOI:** `10.5281/zenodo.6940180` (Version 1, https://zenodo.org/record/6940180)
- **Associated Preprint:** https://doi.org/10.51224/srxiv.260
- **Authors:** Darías Holgado, Léo Jolidon, Guillermo Borragàn, Daniel Sanabria, Nicolas Place
- **License:** `CC-BY-4.0` (matching the source Zenodo repository; see `LICENSE`)

## File layout

- `dataset_description.json`: BIDS dataset metadata, source citation, license, funding, and ethics approval.
- `README.md`: dataset overview, counts, ethics, source citation, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: official CC-BY-4.0 license text.
- `participants.tsv` / `participants.json`: participant table (22 participants).
- `task-mentalfatigue_events.json`: task event column definitions.
- `sub-*/nirs/`: 45 continuous 6-channel 10 Hz SNIRF recordings with sidecars, channel tables, optode tables, coordsystem JSONs, and event tables.
- `derivatives/neuralreport/`: automated NeuralReport quality-control summary.
