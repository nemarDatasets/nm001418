[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001418-blue)](https://doi.org/10.82901/nemar.nm001418)

# EEG-BCI Dataset for "Continuous Tracking using Deep Learning-based Decoding for Non-invasive Brain-Computer Interface"

Source repository: https://kilthub.cmu.edu/articles/dataset/EEG-BCI_Dataset_for_Continuous_Tracking_using_Deep_Learning-based_Decoding_for_Non-invasive_Brain-Computer_Interface_/25360300/1 (`doi:10.1184/R1/25360300.v1`, Version `1`, Licence: `CC-BY-4.0`).
Companion publication: Forenzo, D., Zhu, H., Shanahan, J., Lim, J., & He, B. (2024), *Continuous tracking using deep learning-based decoding for noninvasive brain–computer interface*, PNAS Nexus, 3(4), pgae145 (`doi:10.1093/pnasnexus/pgae145`).

## Scope of This BIDS Conversion
- **Participants**: 28 healthy human participants (`sub-S01`..`sub-S14` Main 8-session substudy; `sub-S15`..`sub-S28` Transfer Learning 4-session substudy).
- **Continuous EEG Recordings**: 2178 62-channel 1,000 Hz Compumedics Neuroscan Quik-Cap (`SynAmps 2/RT`, `M1`/`M2` mastoids not recorded upstream) EEG runs (`eeg/*_task-continuouspursuit_acq-*_run-*_eeg.edf`) totaling **192.2914 hours** across online decoders (`acq-ar`, `acq-eg`, `acq-pn`, `acq-dl`, `acq-tl`, `acq-cl`, `acq-chance`) with 60-second `TrialStart`/`TrialEnd` annotations.
- **Upstream Notes & Omitted Auxiliary Fields**: Auxiliary 25 Hz 2D screen-coordinate vectors (`cursorpos`, `targetpos`, `cursorvel`, `postimes`) inside the MATLAB `.mat` structs and `README.pdf` remain at `doi:10.1184/R1/25360300.v1`; six runs documented in `README.pdf` as uncollected during live experiments (`S02 Se04 PN R02-04`, `S07 Se05 AR R03-04`, `S09 Se01 Chance R01`) are absent upstream.

## Ethics
This study was approved by the Institutional Review Board at Carnegie Mellon University and each subject provided written consent to the protocol before participating.

## Recording Summary & File Organization

- **Participants**: 28 (`sub-S01`..`sub-S28`)
- **Sessions**: 168 sessions (`ses-Se01`..`ses-Se08`; 8 sessions for `sub-S01`..`sub-S14`, 4 sessions for `sub-S15`..`sub-S28`)
- **Recordings**: 2178 continuous EDF files (`task-continuouspursuit`, 192.2914 h total)
- **Channels & Sampling Rate**: 62 EEG channels per recording at 1000 Hz

### Directory layout

The repository contains these dataset files and directories:

```text
.
├── .bidsignore
├── .gitattributes
├── .gitignore
├── CHANGES
├── LICENSE
├── README.md
├── dataset_description.json
├── participants.json
├── participants.tsv
├── .nemar/metadata.json
├── sub-S01/ .. sub-S14/
│   └── ses-Se01/ .. ses-Se08/   (8 sessions per subject)
│       ├── sub-S*_ses-Se*_scans.tsv
│       └── eeg/                 (the five files below per recording)
│           ├── *_eeg.edf
│           ├── *_eeg.json
│           ├── *_channels.tsv
│           ├── *_events.tsv
│           └── *_events.json
├── sub-S15/ .. sub-S28/
│   └── ses-Se01/ .. ses-Se04/   (4 sessions per subject)
│       ├── sub-S*_ses-Se*_scans.tsv
│       └── eeg/                 (same five recording file patterns)
└── derivatives/neuralreport/
    ├── README.md
    ├── dataset_description.json
    ├── report.html
    └── summary.json
```

There are 2,178 matching recording sets, each containing the EDF and four BIDS
sidecars shown above, and 168 session-level `scans.tsv` files.
