<a href="https://i.ibb.co/Q9YQg17/s38-ic84-spec.jpg"><img src="https://i.ibb.co/Q9YQg17/s38-ic84-spec.jpg" alt="Summary statistics of a highly-localized neuronal source decomposed by electroCUDA" width="800"/></a>
<br><sub> Summary statistics of a highly-localized neuronal source decomposed by electroCUDA </sub>

Anatomical preprocessing first uses the iElvis Freesurfer pipeline before import to electoCUDA. EEG preprocesing & analysis is all performed in electroCUDA, which contains modified code from the cited packages/papers. All external code modified for hardware acceleration & other compute optimizations. Some external code modified with feature enhancements & bug fixes.

# Anatomical preprocessing
Anatomical preprocessing follows the [Freesurfer](https://surfer.nmr.mgh.harvard.edu/)-based [iElvis](https://doi.org/10.1016/j.jneumeth.2017.01.022) pipeline with modifications for additional features & improved compute performance. 

1. Process anatomical MRI to reconstruct native & standardized cortical surfaces [all performed on Freesurfer/iElvis; no electroCUDA code]
2. Initialize subject in electroCUDA. Anatomical data is kept in the Freesurfer directory structure.
3. Localize electrode position coordinates, correct post-implantation brain drift & align coordinates to reconstructed cortical vertices [electroCUDA code based on iElvis]
3. Calculate electrode anatomical attributes (e.g. proximal tissue density) & parcellate into standard brain atlases (Desikan-Killiany, HCP-Glasser, Yeo networks, etc) [electroCUDA code based on iElvis]

# iEEG preprocessing
All preprocessing is performed on continuous timecourses, with many routines performed *within-run* to avoid edge artifacts (critical for filtering & time-frequency decomposition).

This pipeline centers around ASR-ICA, a complementary combination of non-stationary & stationary decomposition that [dramatically increases SNR (7-13db)](https://doi.org/10.1093/texcom/tgaa046) & enhances source separation. This is compute-intensive but can noticeably improve subsequent statistical, machine learning & connectivity analyses.

## Denoising
- See main function: [`~/electroCUDA/src/signal/ec_preproc.m`](https://github.com/kevmtan/electroCUDA/blob/master/src/signal/ec_preproc.m)
1. Load raw iEEG data & align psychophysics data (task/behavioral events); multiple runs/blocks are concatenated but no epoching.
2. Identify irredeemably bad channels (empty, loose contact, etc) - check clinician/experimenter notes & enter known irredeemable chans to guide heuristics
3. Identify remaining 'bad' channels with the [ImaGIN classifier](https://www.sciencedirect.com/science/article/pii/S1388245717312002) & other heuristics
4. [Robust detrend](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5915520) within-run to remove slow drifts (DC/impedance/etc). This fits a low-order polynomial on time windows (larger windows per iteration), then fits a high-order polynomial to entire run. Noisy timepoints are updated per iteration & excluded from model fitting. Above-threshold noise is interpolated using robust fitted model.
5. Robust reference all channels to mean of remaining 'good' channels. This applies [rank correction](https://sccn.ucsd.edu/wiki/Makoto%27s_preprocessing_pipeline#Why_should_we_add_zero-filled_channel_before_average_referencing.3F_.2808.2F09.2F2020_Updated.3B_prayer_for_Nagasaki.29) if previous referencing is detected (most amplifiers reference during recording) at first iteration & any further iterations with new 'bad' channels excluded from reference calculation.
6. Remove powerline noise with [Zapline Plus](https://pubmed.ncbi.nlm.nih.gov/35278015). This uses adaptive heuristics to subtract PCA components with high powerline noise (50hz or 60hz depending on recording location) across time windows. In my experience this works best after detrending & referencing but before ASR.
7. Remove non-stationary noise with [artifact subspace reconstruction (ASR)](https://pubmed.ncbi.nlm.nih.gov/30440615/). This uses adaptive heuristics to subtract 'noisy' PCA components across overlapping sliding windows. Heuristics find the 'cleanest' section of the recording, which is used to classify 'noisy' PCA components across sliding windows, updated per iteration. In my experience, ASR works best after detrend, referencing & line noise removal. However, some use it as the first preprocessing step.

## Source decomposition
- See main function: [`~/electroCUDA/src/signal/ec_preprocICA.m`](https://github.com/kevmtan/electroCUDA/blob/master/src/signal/ec_preprocICA.m)

ICA isolates unique sources of neuronal activity & noise (e.g. EMG/EKG/ocular/powerline). ICA transforms multichannel data into independent components (ICs): constituent sources of the recorded signal. Neurogenic ICs should be maximally independent of each other & any noise sources. In my experience (mixed ECoG/sEEG, n=40+), most neurogenic iEEG ICs are highly focal (1-2 electrodes) with occasional 'network-like' cross-regional ICs. Artifactual ICs tend to be localized to known bad channel(s) or specific electrode arrays (e.g. grid-specific noise). 

8. Prepare data for ICA using all redeemable channels. If rank deficiency is detected, dimensionality reduction is performed using channel exclusion or PCA. Heuristics calculate rank-deficiency contribution via leave-one-channel-out permutations, which determines required channel exclusions with priority for worst-ranked bad channels. If too many exclusions are needed, all redeemable channels are kept & PCA is performed instead. Note: PCA can worsen ICA decomposition so channel exclusion is preferred if only 1-2 'not-so-good' chans need excluding. Otherwise, PCA is preferred to maximize data.
9. Run ICA on the rank-sufficient data (dimensionality can't exceed rank). Besides prior step, don't exclude 'bad' but redeemable channels as they improve noise decomposition. 
10. Reconstruct IC timecourses by applying ICA transformation matrices to channel data. IC indices are ordered from highest-to-lowest variance. IC names indicate highest-correlated iEEG channel (entire montage with no repetitions). You now have two datasets: channel data and IC data.
11. Identify bad ICs with ImaGIN. Modified heuristics use classifier results, bad signal metrics (hurst exponent/kurtosis/variance-covariance) & correlation/covariance with known irredeemable channels.
12. Denoise channel data by subtracting 'bad' ICs via backprojection. If only performing channel-space analyses, IC data can be deleted upon completion. If only performing IC-space analyses, this step can be skipped since neurogenic ICs are already isolated from 'bad' ICs. The suffix "s" is appended in filenames after subtraction (see [[installation & setup]]), non-subtracted data are saved without suffix.

## Time-frequency decomposition
- See main function: [`~/electroCUDA/src/signal/ec_preprocTimeFreq.m`](https://github.com/kevmtan/electroCUDA/blob/master/src/signal/ec_preprocTimeFreq.m)

Continuous wavelet transform with Morse wavelets are default, as they account for unequal variance-covariance across frequencies & apply L1-norm to correct the 1/frequency decay of neuronal field potentials. Preformed within-run to avoid edge artifacts.

13. Load denoised dataset(s) & perform continuous wavelet transform for desired frequency range. This generates individual timecourses per frequency or mean timecourses within frequency band of interest (repeat for each desired band)
14. Identify remaining noisy timepoints (spikes, pops, channel-specific artifacts, etc) within each band/frequency per channel/IC... Choose whether to keep, interpolate or remove these timepoints in later analyses.

## Optional steps for gamma or [HFB](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6476542/) bands
ICA on full-spectrum recordings (step 9) is [biased towards lower frequencies](https://sccn.ucsd.edu/mediawiki/images/0/09/IcaRejectionLabPresentation_updated.pdf) due to the 1/frequency decay of neuronal field potentials, which reduces variance at higher frequencies. Thus, lower-frequency activity (mostly delta, theta & alpha) has greatest influence on ICA decomposition. Re-running ICA on high-freq timecourses can result in better decomposition of high-frequency neural & noise sources

15. Rerun ICA using channel timecourses of HFB or gamma activity. Ensure channel data have NOT undergone subtraction of 'bad' ICs to avoid rank deficiency (i.e. Step 12, non-subtracted data saved without suffix "c"). Full-spectrum ICA weights (from Step 9) are used as initial weights. This optimizes ICs for HFB/gamma dynamics without wasting the full-spectrum decomposition.
16. Using high-freq ICA, identify 'bad' ICs & subtract from HFB/gamma channel data (step 11-12 for HFB/gamma only)
17. Identify remaining noisy timepoints (spikes, pops, channel-specific artifacts, etc) in HFB/gamma per channel/IC... Choose whether to keep, interpolate or remove these timepoints in later analyses (step 14 for HFB/gamma only).