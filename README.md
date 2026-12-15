[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001277-blue)](https://doi.org/10.82901/nemar.nm001277)

# Lexical semantics trumps syntax during noun composition in predication and modification contexts: Insights from the N400 and alpha and beta band synchronization

## Overview

Continuous 1,000 Hz 32-channel active-electrode scalp electroencephalography (`EEG`) recorded from 49 native Norwegian-speaking adult participants (`sub-S01`..`sub-S29` and `sub-S31`..`sub-S50`; 50 participant IDs `S01`–`S50` deposited upstream, with `S30` lacking `S30.eeg` in `eeg_data.zip`; cohort demographics reported in Călinescu & Baggio, 2025: `38 F / 11 M`, mean age `23.93` years, range `19–49` years) reading Norwegian sentences word by word in a noun-composition paradigm contrasting syntactic mode (`predication` vs `modification`) and adjective class (`intersective`, `subsective`, `privative`) across `Compose` and syntactic-boundary `Cut` contexts, curated in BIDS-EEG format from version-pinned DataverseNO V1.0 (`doi:10.18710/ilryhb`; Călinescu, 2024; Călinescu & Baggio, *Language, Cognition and Neuroscience*, 2025, `10.1080/23273798.2025.2457975`).

## Scope and Repository Provenance (`DataverseNO V1.0`)

All 49 participants with complete BrainVision triplets and all 51 raw BrainVision (`INT_16`, `0.1 µV` resolution) recordings in `eeg_data.zip` of DataverseNO V1.0 (`101.4015` hours total) are present in this BIDS dataset:
- **Upstream incomplete triplet (`S30`)**: In `eeg_data.zip` of DataverseNO V1.0, participant `S30` includes `S30.vhdr` and `S30.vmrk` without the binary `S30.eeg` signal file (`155` files total inside `eeg data/`). `S30` is therefore omitted from the BIDS `sub-*` directories and `participants.tsv`, leaving `49` complete EEG participants (`sub-S01`..`sub-S29`, `sub-S31`..`sub-S50`). Note `00_README_file.txt` also records that one additional participant was excluded during study preprocessing due to `< 20` artifact-free trials per condition.
- **Interrupted/resumed sessions (`run-01`, `run-02`)**: As documented in upstream `00_README_file.txt`, recording was briefly interrupted and resumed due to technical issues for two participants (`sub-S19`, `sub-S40`, upstream suffix `_2`), yielding `run-01` and `run-02` for those two participants and a single continuous recording for the remaining 47 complete participants (`51` recordings total).
- **Behavioral and norming CSVs**: Summary comprehension-question metrics (`comprehension_trials`, `comprehension_accuracy`, `mean_rt_ms`, `paper_analysis_status`) from `Cut_Comp_Adj_behavioral.csv` are integrated into `participants.tsv` for all 49 complete EEG participants; `cloze_prob_mod.csv` (an online Ibex Farm sentence-completion norming table from 30 separate non-EEG participants, Sec. 2.2) and `00_README_file.txt` are omitted from the BIDS EEG tree and referenced via `SourceDatasets`.
- **Authors note**: `dataset_description.json` `Authors` matches the DataverseNO V1.0 creator metadata (`["Lia Călinescu"]`), while the companion journal article is co-authored by Lia Călinescu and Giosuè Baggio (`10.1080/23273798.2025.2457975`).

## Acquisition, Channels, and Task Label Key

- **Task label (`task-nouncomposition`)**: Derived from the study protocol (*noun composition in predication and modification contexts*, Sec. 2.2–2.3). Participants read 448 Norwegian sentences (336 experimental sentences crossing `intersective`, `subsective`, and `privative` adjectives and transitive `verbs` with `Compose` vs syntactic-boundary `Cut` conditions, plus 152 fillers) presented one word at a time (`350 ms` word duration, `350 ms` ISI) across 16 blocks, answering a `Yes`/`No` comprehension question (`F`/`J` keys) after `71%` of trials.
- **EEG hardware (`Brain Products actiCAP`, `BrainVision Recorder Professional V. 1.20.0701`)**: Recorded at `SamplingFrequency = 1000 Hz` (`PowerLineFrequency = 50 Hz` at NTNU, Norway; electrode impedance `< 5 kOhm`; `10 s` hardware high-pass time constant corresponding to `low_cutoff = 0.0159 Hz`, amplifier anti-aliasing `HighCutoffFrequencyHz = 1000.0 Hz`, and online BrainVision Recorder software low-pass filter `CutoffFrequencyHz = 150.0 Hz`, giving effective recorded passband `0.0159–150.0 Hz`) referenced online to a dedicated left-mastoid reference electrode. Note that while `00_README_file.txt` lists 31 channel names in prose, all 51 `.vhdr` headers record `32` `EEG` channels (`Fp1`..`PO10`, including both `Ch17 = TP9` and right-mastoid `Ch22 = TP10` used offline for average-mastoid re-referencing).
- **Events (`*_events.tsv` / `events.json`)**: All `80361` stimulus/response markers across `34` unique BrainVision marker codes are extracted directly from the `.vmrk` files (`New Segment` acquisition timestamps scrubbed to blank). Because the numeric trigger-to-condition lookup table is not provided in DataverseNO V1.0 or the companion paper, all `34` raw marker codes are preserved verbatim with description `"not documented upstream"`.

## Ethics, Registration, and Source Provenance

- **Consent and Data Protection Registration** (`10.1080/23273798.2025.2457975`, Section 2.1): "Participants signed an informed consent sheet before each session and received a voucher for their participation. The study was registered with the Norwegian Center for Research Data (NSD; project number 731250)." (`EthicsApprovals` is omitted from `dataset_description.json` because Norwegian non-medical language EEG studies register with NSD rather than a medical ethics committee.)
- **Source Dataset (version-pinned V1.0)**: https://doi.org/10.18710/ilryhb (`10.18710/ilryhb`, Version `1.0`, `CC0-1.0`)
- **Companion Publication**: https://doi.org/10.1080/23273798.2025.2457975

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets) generated by `nemar-digest neural-report` (`NeuralReport`).

