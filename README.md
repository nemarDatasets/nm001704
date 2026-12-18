[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001704-blue)](https://doi.org/10.82901/nemar.nm001704)

# The encoding of stochastic regularities is facilitated by action-effect predictions

Raw EEG data from a study investigating how action-effect predictions facilitate the encoding of stochastic regularities. 14 healthy adult participants performed a choice reaction-time task in which they produced tone sequences by button presses (SPEC and UNSPEC conditions).

- **Source:** https://doi.org/10.5281/zenodo.4264854 (Version 1, Zenodo record 4264854, CC-BY-4.0)
- **License:** CC-BY-4.0
- **Subjects:** 14 (sub-01 to sub-14); 8 male; mean age 23.3 years; 16 BrainVision sets (sub-06 and sub-08 each have two runs run-01 and run-02 corresponding to upstream files s06, s06-1 etc)
- **Modality:** EEG (BrainVision, 500 Hz, 32 channels, 24.5488 h)
- **Task:** topdownstreg (SPEC specific action-effect mapping, UNSPEC unspecific)

## Conversion

All 16 BrainVision recording sets from Zenodo were converted. Two PCA solution files PCA_active_14subj_Geomin2.ept and PCA_passive_14subj_Geomin2.ept (BESA .ept format, not BIDS-compatible) were quarantined and excluded. BrainVision .vhdr DataFile/MarkerFile references updated to BIDS-compliant filenames.

sub-06 and sub-08 each have two runs corresponding to upstream filenames: e.g., sub-06 run-01 maps to 2021xxxx_137_...? Actually original filenames include s06 and s06-1 variants (see Zenodo listing). BIDS run labels preserve that original multiplicity without interpreting as partial vs main; both runs are included as recorded.

## EEG parameters

- Channels: 32 EEG/EOG (10/20)
- Sampling: 500 Hz
- Format: BrainVision binary
- Recording durations: sum 24.5488 h (88376 s)

## Task and events

Task topdownstreg with SPEC/UNSPEC conditions. Trigger codes present in events.tsv across dataset: S 11, S 12, S 13, S 21, S 22, S 23, S 99, S111, S112, S113, S211, S212, S213, S254, S255 (15 distinct codes; S 14 not observed). No trigger code documentation found in Zenodo record description (checked) and paper methods excerpt not openly accessible beyond abstract via EuropePMC timeout. Codes are preserved raw; see task-topdownstreg_events.json Levels noting each code present and referencing paper doi:10.1038/s41598-021-86095-4 for mapping attempt.

## Ethics

The Ethics Advisory Board of Leipzig University approved the study procedure, in agreement with the Declaration of Helsinki (code of approval: 2020.02.24_eb_41).

## Authors

Korka, Betina; Erich Schröger; Andreas Widmann (order from Zenodo record 4264854)

## References

- Source: https://doi.org/10.5281/zenodo.4264854
- Paper: Korka et al. 2021 Sci Rep doi:10.1038/s41598-021-86095-4
