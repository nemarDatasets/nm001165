[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001165-blue)](https://doi.org/10.82901/nemar.nm001165)

# EEG Dataset and Processing script Associated with the Manuscript, "Using the Time-varying Drift Rate, the Signal Suppression and the Utility Maximisation to Account for Road Crossing Decisions".

This BIDS derivative contains continuous EEG from all 24 laboratory participants in Experiment 2 of Lin et al.'s virtual road-crossing study. It includes all 24 downsampled BDF recordings, one per participant, totalling 14.926389 hours. The behavioural archive (`eeg_data.zip`) and processing scripts (`eeg_scripts.zip`) remain on Zenodo. The online experiment is outside the scope of this collection.

## Source

Yi Shin Lin, Jac Billington, Aravinda Ramakrishnan Srinivasan, Matteo Leonetti and Gustav Markkula. Zenodo, v2, [10.5281/zenodo.8346121](https://doi.org/10.5281/zenodo.8346121). The [dataset record](https://zenodo.org/records/8346121) licenses the files under CC-BY-4.0.

The [companion manuscript](https://doi.org/10.31234/osf.io/h5qwa) describes the EEG experiment on pp. 36–37. Appendix D links to the earlier release of the same record. The two archives have identical checksums across releases, and v2 adds the BDF files used here.

## Task and acquisition

`task-roadcrossing` denotes the first-person pedestrian decision task in Unity. Participants completed a practice block followed by four test blocks of 32 trials. The task varied vehicle approach direction (left or right) and time to arrival (2.5, 3, 3.5 or 4 seconds).

The authors acquired EEG with BioSemi ActiveTwo at 1024 Hz and immediately reduced the sampling rate to 256 Hz with ActiTools 9.01. The BDF headers specify a 52 Hz low-pass filter. These recordings precede the later interpolation, average referencing, filtering and artifact correction described in the paper. The BDF identification fields and start timestamps use anonymized placeholders. The scans tables omit acquisition times (`n/a`).

Each file has 73 channels. The 64 scalp EEG channels use the BioSemi CMS/DRL acquisition system. EXG1–2 and EXG3–4 measure horizontal and vertical eye movements, respectively (4 EOG). EXG5–6 are mastoid electrodes and EXG7–8 are unused auxiliary inputs (4 MISC). Status is the digital trigger channel (1 TRIG).

## Events and quality control

The 18,640 event rows record nonzero states of the low byte of Status at the first sample or at a change of state. Returns to zero are omitted. Values are hardware codes, not corrected behavioral responses. The authors' label correction script discusses timing and code ambiguities.

The light-tier NeuralReport in [report.html](derivatives/neuralreport/report.html) is stored directly in Git. Its [summary](derivatives/neuralreport/summary.json) gives the inventory for all 24 recordings. The automated report uses a subset for its event analysis and does not establish a task response.

The HTML file is part of the Git checkout and opens without an annex download. Its SHA-256 checksum is `3698c009792537ffa8f94fc6f25718878459f45a6166784d7006e15337faa8a8`. The BDF recordings remain in the annex.

## Ethics

Lin et al. state on p. 15, in the Experiment 1 methods alongside the recruitment criteria per experiment:

> The study received ethical approval from the School of Psychology Research Ethics Committee at the University of Leeds on 24 January 2021 under the reference number PSYC-199.

The authors refer to the ethics plan for the experiments on p. 16 and describe the laboratory EEG procedure on p. 36.

## Directory layout

```text
dataset_description.json       Dataset metadata and provenance
README.md                      This documentation
CHANGES                        Version history
LICENSE                        License text
participants.tsv/json          Subject inventory and column definitions
derivatives/neuralreport/      QC report
sub-*/                         Per-subject BIDS data directories
```
