<a href="https://i.ibb.co/Q9YQg17/s38-ic84-spec.jpg"><img src="https://i.ibb.co/Q9YQg17/s38-ic84-spec.jpg" alt="Summary statistics of a highly-localized neuronal source decomposed by electroCUDA" width="800"/></a>
<br><sub> Summary statistics of a highly-localized neuronal source decomposed by electroCUDA </sub>

# Anatomical preprocessing
Anatomical preprocessing follows the iElvis pipeline with modifications iElvis ollows the Freesurfer-based

1. Process anatomical MRI to reconstruct native & standardized cortical surfaces [all performed on Freesurfer/iElvis; no electroCUDA code]
2. Localize electrode position coordinates, correct postimplantation brain drift & align coordinates to reconstructed cortical vertices [electroCUDA code based on iElvis]
3. Calculate electrode anatomical attributes (e.g. proximal tissue density) & parcellate into standard brain atlases (Desikan-Killiany, HCP-Glasser, Yeo networks, etc) [electroCUDA code based on iElvis]

# EEG preprocessing

Unlike most EEG toolboxes, all preprocessing is performed on continuous EEG data, with many routines performed *within-run* to avoid edge artifacts (critical for filtering & time-frequency decomposition). Data are never epoched during preprocessing & most analyses.

## Early-stage preprocessing
1. Load raw EEG data & temporally align to task/behavioral events; concatenate runs/blocks if needed.
2. Identify irredeemably bad channels (empty, loose contact, etc)
3. Identify remaining 'bad' channels with pre-trained classifier
4. Robust detrend each run: fit low-order polynomial to entire run to clean slow drifts (e.g. DC drift) & interpolate channel-specific artifacts (e.g. impedance pops)  
9. Robust reference all channels to iterative mean of all remaining 'good' channels (including classifier results). Apply [rank correction](https://sccn.ucsd.edu/wiki/Makoto%27s_preprocessing_pipeline#Why_should_we_add_zero-filled_channel_before_average_referencing.3F_.2808.2F09.2F2020_Updated.3B_prayer_for_Nagasaki.29) at first iteration if previously-referenced & any further iterations where channels are rejected from reference.



## Source separation
The default source separation method is Independent Components Analysis (ICA), which isolates stationary sources of neurogenic activity, pathological activity (e.g. HFOs) & noise (e.g. EMG/EKG/blinks/powerline). However, ICA has poor isolation of non-stationary sources (e.g. channel-specific artifacts/impedance shifts/DC drift). Alternatively, both stationary & non-stationary noise can be isolated from neurogenic activity using Artifact Subspace Reconstruction (ASR) or Denoising Source Separation (DSS). Note that ASR/DSS are only suited for denoising channel data -- they don't isolate *between* neurogenic sources. ICA works well for neural source separation *and* channel denoising.


8. Interpolate timepoints containing non-stationary & channel-specific noise
9. Robust average reference all channels to iterative mean of all remaining 'good' channels. Apply [rank correction](https://sccn.ucsd.edu/wiki/Makoto%27s_preprocessing_pipeline#Why_should_we_add_zero-filled_channel_before_average_referencing.3F_.2808.2F09.2F2020_Updated.3B_prayer_for_Nagasaki.29) at first iteration (correct for any previous referencing) & any further iterations where channels are rejected from reference.
10. Calculate data rank from all redeemable channels; if rank-deficient, exclude a 'bad' channel that contributes to rank-deficiency
11. Run ICA (or other source separation technique) on all redeemable channels except for any rank-impairing channels. Include 'bad' but redeemable chans to improve isolation of noise sources 
12. Reconstruct independent component (IC) timecourses from *raw* EEG data (no denoising or rereferencing)
13. Identify non-neurogenic & pathological ICs with pre-trained classifer

## Main preprocessing
Less aggressive detrending & bad timepoint identification relative to source separation preprocessing

14. Load raw EEG data & discard any channels excluded from ICA 
15. Robust detrend within runs (same as step 6) using more conservative thresholds to preserve data fidelity 
16. Robust average reference all channels (same as step 9)
17. Reconstruct IC timecourses. This results in two EEG datasets: channel timecourses & IC timecourses
18. Decide which dataset(s) you want to analyze: channels, ICs, or both. Apply forthcoming steps to dataset(s) of interest.
19. Subtract non-neurogenic/pathological ICs from channel timecourses to remove stationary noise (**unless running ICA again in step 25**). Subtracted channel data & neurogenic ICs should be isolated from stationary noise sources. If using ASR/DSS, subtracted channel data should be isolated from both stationary & non-stationary noise. 
20. Robust detrend again (same as step 15) using even more conservative thresholds to reduce remaining non-stationary noise
21. Identify remaining noisy timepoints (spikes, pops, channel-specific artifacts, etc) per channel/IC... Choose whether to keep, interpolate or remove these timepoints in later analyses

## Time-frequency decomposition
Morse wavelets are used by default as they account for unequal variance-covariance across frequencies. Frequency data are L1-normalized for 1/frequency decay.

22. Load denoised dataset(s) but **don't** remove/interpolate bad timepoints identified in step 21
23. Run continuous wavelet transform for the frequency range of interest (separately per run to avoid edge artifacts). This generates individual timecourses per frequency or mean timecourses within frequency band(s) of interest
24. Identify noisy timepoints (spikes, pops, channel-specific artifacts, etc) within each frequency/band for each channel/IC

## Extra steps for high-frequency bands
This applies if analyzing gamma or [HFB](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6632564/) bands. ICA on full-spectrum EEG (step 11) is [biased towards lower frequencies](https://sccn.ucsd.edu/mediawiki/images/0/09/IcaRejectionLabPresentation_updated.pdf) due to the 1/frequency decay of field potentials. In other words, variance decreases at higher frequencies, which biases ICA towards lower-frequency activity (mostly delta, theta & alpha). Running ICA again on high-freq timecourses results in much better decomposition of high-frequency neural & noise sources.

25. Run ICA again on channel data for HFB or gamma. Ensure channel data have NOT undergone subtraction of non-neurogenic/pathological ICs to avoid rank deficiency (i.e. make sure Step 19 was skipped). Use the full-spectrum ICA weights (from Step 11) as starting weights for high-freq ICA. This optimizes ICs for gamma or HFB while retaining some correspondence to full-spectrum ICs. 
26. Using high-freq ICA, subtract non-neurogenic/pathological ICs from HFB/gamma channel data (step 19 but applied to HFB/gamma only)
27. Using full-spectrum ICA, subtract non-neurogenic/pathological ICs from full-spectrum channel data (same as step 19)
28. Identify remaining noisy timepoints per channel/IC for HFB/gamma (step 24 for HFB/gamma only)