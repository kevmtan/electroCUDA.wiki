<a href="https://i.ibb.co/Q9YQg17/s38-ic84-spec.jpg"><img src="https://i.ibb.co/Q9YQg17/s38-ic84-spec.jpg" alt="Summary statistics of a highly-localized neuronal source decomposed by electroCUDA" width="800"/></a>
<br><sub> Summary statistics of a highly-localized neuronal source decomposed by electroCUDA </sub>

# Anatomical preprocessing
Anatomical preprocessing follows the iElvis pipeline with modifications iElvis ollows the Freesurfer-based

1. Process anatomical MRI to reconstruct native & standardized cortical surfaces [all performed on Freesurfer/iElvis; no electroCUDA code]
2. Localize electrode position coordinates, correct postimplantation brain drift & align coordinates to reconstructed cortical vertices [electroCUDA code based on iElvis]
3. Calculate electrode anatomical attributes (e.g. proximal tissue density) & parcellate into standard brain atlases (Desikan-Killiany, HCP-Glasser, Yeo networks, etc) [electroCUDA code based on iElvis]

# EEG preprocessing

Unlike most EEG toolboxes, all preprocessing is performed on continuous EEG data, with many routines performed *within-run* to avoid edge artifacts (critical for filtering & time-frequency decomposition). Data are never epoched.

## Denoising
1. Load raw EEG data & temporally align to task/behavioral events; concatenate runs/blocks if needed.
2. Identify irredeemably bad channels (empty, loose contact, etc)
3. Identify remaining 'bad' channels with pre-trained classifier (ImaGIN)
4. Robust detrend each run: fit low-order polynomial to entire run to clean slow drifts (e.g. DC drift) & interpolate channel-specific artifacts (e.g. impedance pops)  
5. Robust reference all channels to iterative mean of all remaining 'good' channels (including classifier results). Apply [rank correction](https://sccn.ucsd.edu/wiki/Makoto%27s_preprocessing_pipeline#Why_should_we_add_zero-filled_channel_before_average_referencing.3F_.2808.2F09.2F2020_Updated.3B_prayer_for_Nagasaki.29) if already referenced before 1st iteration & any further iterations with new channel exclusions from the average reference.
10. Clean data with artifact subspace reconstruction (ASR), which is a non-stationary denoising technique that subtracts bad PCA components across overlapping sliding windows. This cleans powerline noise, impedance drifts, noise bursts & channel-specific artifacts. In my experience ASR works best after detrending & average referencing but some use it as the first preprocessing step.

## Source separation
Independent Components Analysis (ICA) isolates stationary sources of neurogenic activity & noise (e.g. EMG/EKG/blinks/powerline/epileptic HFOs). Neurogenic activity is decomposed into maximally-independent neuronal sources, which should be isolated from each other & any remaining stationary noise sources. The ASR/ICA combination dramatically improves SNR & unmixes the sources of EEG signal: ideal for machine learning & information flow analyses.

6. Calculate data rank from all redeemable channels. If rank-deficient (ASR almost always results in rank-deficiency), perform PCA using all redeemable channels to match data dimensionality and rank.
7. Run ICA on the rank-sufficient data. channels. Include 'bad' but redeemable channels/PCA components to improve noise decomposition 
8. Reconstruct independent component (IC) timecourses by applying transformation matrices to channel data. This results in two datasets: channel data & IC data -- apply further steps to dataset(s) of interest
9. Identify bad ICs with pre-trained classifier (ImaGIN)
10. Subtract bad ICs from channel data for stationary denoising. **SKIP THIS STEP if re-running ICA on these data** (e.g. high-frequency ICA). If only performing channel-space analyses, IC data can now be deleted 
12. Identify remaining noisy timepoints (spikes, pops, channel-specific artifacts, etc) per channel/IC... Choose whether to keep, interpolate or remove these timepoints in later analyses

## Time-frequency decomposition
Morse wavelets are used by default as they account for unequal variance-covariance across frequencies. Frequency data are L1-normalized for 1/frequency decay.

13. Load denoised dataset(s) but **don't** remove/interpolate bad timepoints identified in previous steps
14. Run continuous wavelet transform for the frequency range of interest (separately per run to avoid edge artifacts). This generates individual timecourses per frequency or mean timecourses within frequency band(s) of interest
15. Identify noisy timepoints (spikes, pops, channel-specific artifacts, etc) within each frequency/band for each channel/IC

## Optional steps for gamma or [HFB](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6632564/) bands
ICA on full-spectrum EEG (step 7) is [biased towards lower frequencies](https://sccn.ucsd.edu/mediawiki/images/0/09/IcaRejectionLabPresentation_updated.pdf) due to the 1/frequency decay of field potentials. Essentially, variance decreases at higher frequencies, resulting in decomposition bias for lower-frequency sources (mostly delta, theta & alpha). Running ICA again on high-freq timecourses can result in better decomposition of high-frequency neural & noise sources.

16. Run ICA again on channel timecourses of HFB or gamma activity. Ensure channel data have NOT undergone subtraction of 'bad' ICs to avoid rank deficiency (i.e. make sure Step 10 was skipped). Use full-spectrum ICA weights (from Step 7) as initial weights for high-freq ICA. This optimizes ICs for gamma or HFB while retaining some correspondence to full-spectrum ICs. 
17. Using high-freq ICA, subtract 'bad' ICs from HFB/gamma channel data (step 10 for HFB/gamma only)
18. Identify remaining noisy timepoints per channel/IC for HFB/gamma (step 12 for HFB/gamma only)
19. If interested in full-spectrum or lower-frequency activity, subtract 'bad' ICs from full-spectrum channel timecourses (step 10 can now be performed)
20. If interested in channel timecourses of lower-frequency activity, redo time-frequency decomposition of those freqs using output of previous step. This doesn't apply to IC timecourses as they're already isolated from noise sources