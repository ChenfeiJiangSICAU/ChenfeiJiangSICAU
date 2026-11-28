# Chenfei Jiang

Undergraduate Researcher in EEG Signal Processing, Brain-Computer Interfaces, and Machine Learning  
College of Information Engineering, Sichuan Agricultural University (`chenfeijiangsicau@outlook.com`)

### Open-Source Contributions (SCCN / UC San Diego)

| Repository | Pull Request | Summary | Status |
| :--- | :--- | :--- | :--- |
| `sccn/eeglab` | [#986](https://github.com/sccn/eeglab/pull/986) | Make `runica` deterministic by default for reproducible ICA decomposition | Merged |
| `sccn/eeglab` | [#987](https://github.com/sccn/eeglab/pull/987) | Use unbiased random signs in `erpimage` `erpalpha` permutation test | Merged |
| `sccn/eegprep` | [#691](https://github.com/sccn/eegprep/pull/691) | Fix five MATLAB EEGLAB reference CI failures (Optimization Toolbox / `fminunc` guard, `assert_matlab_struct_near`, `kmeanscluster`, `pop_copyset`) | Open |
| `sccn/eegprep` | [#697](https://github.com/sccn/eegprep/pull/697) | Implement `topoplot` `emarker`/`emarker2` MATLAB visual parity, option allow-list, and wrapper option splitting (`pop_spectopo`, `pop_envtopo`, `pop_timtopo`) | Open |

### Manuscripts Under Review (First Author)

- **BW-GeoTTA**: *Prior-Matched Bures-Wasserstein Geodesic Adaptation with Mahalanobis Shift Gating for Heterogeneous EEG Foundation Models* (*Biomedical Signal Processing and Control*, under review). Source-free, backpropagation-free streaming geometric test-time adapter (`<45 kB`, `0.45 ms/trial`) evaluated across `CBraMod`, `LUNA-Base/Large`, and `MIRepNet` on `OpenBMI`, `BNCI2014-001`, `Sleep-EDF-78`, and `EESM17` ear-EEG.
- **DOF-FST-LTT-DS**: *Subject-Level Risk-Controlled Causal Dynamic Stopping for Wearable Dry-Electrode SSVEP-BCIs via Horizon-Calibrated Degrees-of-Freedom Scoring* (*Biomedical Signal Processing and Control*, under review). Strictly causal, model-agnostic Fixed-Sequence Learn-then-Test calibration compiled into a `0.0001 ms/step` 1D lookup table, validated across 172 subjects (Wearable dry-electrode SSVEP + 40-target BETA).

*(Manuscript drafts and reproduction code are available upon request and will be made public upon publication.)*

### Selected EEG Repositories

- [EEG-Denoising-Method-Based-on-Wavelet-Transform-and-ICA-Python](https://github.com/ChenfeiJiangSICAU/EEG-Denoising-Method-Based-on-Wavelet-Transform-and-ICA-Python): Offline EDF scalp EEG denoising combining 6-level `sym8` wavelet thresholding with Extended Infomax ICA and ICLabel.
- [Comparation-of-ASR-and-ICanclean-style-CCA-noise-reduction-on-EEG](https://github.com/ChenfeiJiangSICAU/Comparation-of-ASR-and-ICanclean-style-CCA-noise-reduction-on-EEG): Python benchmark comparing ASR and iCanClean-style EEG-IMU CCA on MobileBCI walking data, quantifying stride-frequency suppression against ERP peak retention.
- [DOC-classifier-with-2D-CNN](https://github.com/ChenfeiJiangSICAU/DOC-classifier-with-2D-CNN): Leakage-safe 5-fold patient-level STFT + ResNet18 pipeline for Disorders of Consciousness (MCS vs. VS/UWS) classification with bootstrap CIs, permutation tests, calibration, and Grad-CAM.
