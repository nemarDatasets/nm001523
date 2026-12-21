[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001523-blue)](https://doi.org/10.82901/nemar.nm001523)

# Individualized mental fatigue does not impact neuromuscular function and exercise performance

## Overview

BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: raw`, SNIRF) conversion of the public Zenodo fNIRS dataset *"Individualized mental fatigue does not impact neuromuscular function and exercise performance"* (`doi:10.5281/zenodo.6940180`, Version 1, `CC-BY-4.0`; Holgado, Jolidon, Borragàn, Sanabria, & Place, 2023; preprint `doi:10.51224/srxiv.260`).

- **Subjects:** 22 participants (`sub-01`..`sub-22`)
- **Sessions:** 42 sessions (`ses-CON`: 21, `ses-FAT`: 21), each with one recording
- **Recordings:** 45 continuous fNIRS SNIRF recordings (`task-mentalfatigue`): 42 in `ses-*` sessions and 3 with no session entity (`sub-01`, `sub-08`, `sub-18`, in `sub-*/nirs/`)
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
- `sub-*/ses-CON/nirs/` and `sub-*/ses-FAT/nirs/`: 42 session recordings (`sub-<label>_ses-<CON|FAT>_task-mentalfatigue_nirs.snirf`), each with `_nirs.json`, `_channels.tsv`, `_optodes.tsv`, `_coordsystem.json`, and `_events.tsv` sidecars.
- `sub-01/nirs/`, `sub-08/nirs/`, `sub-18/nirs/`: 3 recordings with no session entity, with the same sidecars.
- No `*_scans.tsv` files are present.
- `.bidsignore` and `.gitignore`: both exclude `.nemar/`.
- `.gitattributes`: Git attribute settings for text and metadata files.
- `.github/workflows/`: repository CI workflows (BIDS validation, version check, PR merge handler).
- `.nemar/metadata.json`: NEMAR platform metadata (not part of the BIDS dataset).
- `derivatives/neuralreport/`: automated NeuralReport quality-control summary (`README.md`, `dataset_description.json`, `summary.json`, `report.html`).
