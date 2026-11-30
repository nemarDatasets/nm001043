[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001043-blue)](https://doi.org/10.82901/nemar.nm001043)

# High-frequency visual stimulation can increase medial temporal lobe ripple oscillation density

## What this dataset is

Derived data from eight epilepsy patients with depth (sEEG) or foramen ovale electrodes in or near the hippocampus, recorded during high-frequency visual stimulation (Keil et al., Communications Medicine 2026). The source release contains, per participant, short segments of one preprocessed bipolar channel around each detected sharp-wave ripple (`*_SWRs_ECoG_*.mat`), plus ripple and peak tables. Each file here stores the segments of one condition back to back (`RecordingType` is `epoched`). It is not a continuous recording.

## Source and license

- Source record: https://osf.io/yck7t/ (doi:10.17605/osf.io/yck7t)
- License on the source record: CC-BY 4.0 (OSF API)
- Paper: https://doi.org/10.1038/s43856-026-01846-6

## Conversion for NEMAR

Segments were written to BrainVision in their stored order. Participant table (sex, age range, implantation type, hemisphere, target area, centre) is transcribed from the paper's participant table.

## Known limitations

- Amplitude unit: the source files do not state a unit. Values of two orders of magnitude were found across centres; files whose median s.d. was below 1e-3 were assumed to be in volts and multiplied by 1e6, the others were taken as microvolts. This scaling is an inference from the amplitudes, not a statement of the source.
- Segments are discontinuous; segment boundaries are in events.tsv.
- Electrode coordinates are not provided by the source (`n/a`).

## Ethics

> The experiment was conducted in accordance with the 2008 Declaration of Helsinki and was approved by the ethics committee of the University of Potsdam (Application 43/2023) and Ärztekammer Westfalen-Lippe (Application 2024-024-f-S).

Source of this statement: Keil et al. 2026, doi:10.1038/s43856-026-01846-6 (Europe PMC PMC13458760), checked verbatim on 2026-11-28.

## How to cite

Cite the OSF record (doi:10.17605/osf.io/yck7t) and Keil et al., Communications Medicine 2026, doi:10.1038/s43856-026-01846-6.
