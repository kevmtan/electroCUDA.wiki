ElectroCUDA is intended for workstations & HPC nodes (higher-end gaming PCs might suffice). 

For better performance, run Matlab without IDE `matlab -nodisplay` or use the [Matlab compiler](https://www.mathworks.com/products/compiler.html).

## Development environment

Default electroCUDA settings are optimized for the below environment, adjust accordingly.
- Software: Ubuntu 22.04, Matlab 2022b & CUDA Toolkit 11.8
- Hardware: AMD Epyc Milan 24c/48t, Nvidia RTX3060 12gb & DDR4 ECC RAM 256gb.

Linux users: I highly recommend [kernel 6.0](https://arstechnica.com/gadgets/2022/10/linux-6-0-arrives-with-support-for-newer-chips-core-fixes-and-oddities/) or higher, which contains numerous multi-core optimizations that noticeably improve electroCUDA runtime (validated for AMD Ryzen/Epyc, likely true for Intel 11th gen+ CPUs)

## Dependencies
All dependencies are free & open-source except for Matlab & CUDA. I hope to go fully open-source by switching to [Julia](https://julialang.org/) as it matures. Python & R are currently out of the question: can't compete with the [FLOPS](https://en.wikipedia.org/wiki/FLOPS) of Matlab or Julia.

### Integrated dependencies
These dependencies have been modified & integrated into the main source code [`~/src`](https://github.com/kevmtan/electroCUDA/tree/master/src) or pre-compilation source code [`~/bin/private`](https://github.com/kevmtan/electroCUDA/tree/master/bin/private)
- [ImaGIN](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5819872/) – iEEG bad channel classifier. **You must train on your machine**, see [`~/electroCUDA/lib/ec_ImaGIN`](https://github.com/kevmtan/electroCUDA/blob/master/lib/ec_ImaGIN/ec_setup_ImaGIN.m)
- [CUDAICA](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3395116/) – Infomax ICA with GPU acceleration (20x faster than CPU). You should [recompile on your machine](https://github.com/aojeda/misc_scripts/blob/master/install_cudaica.md) for hardware optimizations. Precompiled binaries are included as a last resort
- [AMICA](https://doi.org/10.1016/j.neuroimage.2018.08.001) – robust & nonstationary ICA with adaptive mixtures, better than Infomax but slow (CPU only, working on CUDA implementation)
- [NoiseTools](http://audition.ens.fr/adc/NoiseTools/) – EEG preprocessing tools
- [Zapline Plus](https://pubmed.ncbi.nlm.nih.gov/35278015/) – adaptive electrical powerline denoising (e.g. 50hz/60hz AC currrent)
- [Artifact Subspace Reconstruction (ASR)](https://doi.org/10.1109/embc.2018.8512547) – adaptive nonstationary denoising of field potential recordings
- [iELVis](https://doi.org/10.1016/j.jneumeth.2017.01.022) – anatomical preprocessing for intracranial electrodes
- [Image Similarity Toolbox](https://doi.org/10.1167/13.13.25) – Analyze visual similarity of stimuli images


### Included dependencies
Remove packages that you already have from [`~/deps`](https://github.com/kevmtan/electroCUDA/tree/master/deps) and set paths for existing installs
- [Manopt](https://www.manopt.org) – Optimization toolbox for matrices & manifolds
- [VLFeat](https://www.vlfeat.org) – Computer vision algorithms (CUDA & CPU)
- [MatConvNet](https://www.vlfeat.org/matconvnet) – Deep convolutional neural networks (CUDA & CPU)
- [NoiseTools](http://audition.ens.fr/adc/NoiseTools/) - EEG preprocessing tools
- [iELVis](https://doi.org/10.1016/j.jneumeth.2017.01.022) - anatomical preprocessing for intracranial electrodes
- [cbrewer2](https://github.com/scottclowe/cbrewer2) - Colorbrewer 2: color palates optimized for scientific visualization (colorblind-friendly)

### Excluded dependencies
These have to be installed yourself & are not included in this repository. 

- [MATLAB](https://www.mathworks.com/products/matlab.html) – required for everything, sorry! Ideally use Matlab 2022b+, must use 2020a+ due to threaded parallelization & table functionality. 
    - Statistics & Machine Learning Toolbox
    - Signal Processing Toolbox
    - Wavelet Toolbox
    - Parallel Computing Toolbox
- [CUDA](https://developer.nvidia.com/about-cuda) – required for GPU acceleration (you need a Nvidia CUDA GPU!)
- [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki) – required for anatomical preprocessing
- [EEGLAB](https://sccn.ucsd.edu/eeglab/index.php) – required for ASR & import/export between electroCUDA & EEGLAB formats
- [NeuralAct](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5580037/) – required for projecting intracranial activity directly onto cortical surfaces
- [GRAMM](https://doi.org/10.21105/joss.00568) – required for some statistical data visualization


## Filestructure

### Set directories
Set directories in [`~/user/AddPaths.m`](https://github.com/kevmtan/electroCUDA/blob/master/user/AddPaths.m)
- dirCode – base directory where you placed electroCUDA code (e.g. ~/electroCUDA)
- dirMain – base directory for subject data
- dirFreesurfer – Freesurfer subject directory
- path_cudaica – full path to CUDAICA executable binary (compiled)

### Code
Contents of [`~/dirCode`](https://github.com/kevmtan/electroCUDA/tree/master/):
- /bin – compiled binaries
- /deps – included dependencies
- /lib – included libraries
- /src – main source code 
- /user – options & specifications per project (each user must edit, move away from Git folder to avoid overwriting during updates)

### Subject data

Files within `~/dirMain/subjectID/task`:
- `x[suffix]_s[ID]_[task].mat` – "x" matrices contain continuous timecourses for each channel or independent component. Field potential & single-band data is 2D while spectral (multi-freq) data is 3D:
    - Indexing: `x(frame,channel)` `x(frame,component)` `x(frame,channel,frequency)` `x(frame,component,frequency)`
- `n[suffix]_s[ID]_[task].mat` – "n" structs contain metadata for corresponding "x" matrices
- `chNfo_s[ID].mat` – "chNfo" tables contain metadata per channel. `chNfo.bad` is a nested table of bad channel metrics. NOTE: independent component metadata stored in `n.icNfo`
- `psy_s[ID]_[task].mat` - "psy" tables contain psychophysics data (trial type, stimuli, RT, etc) aligned to each frame of "x". Note: resampling from original sampling rate also resamples "psy", saved separately with sampling rate appended to filename e.g. `psy100_s22_stroop.mat`
- `taskNfo_s[ID]_[task].mat` – "taskNfo" tables contain metadata per trial

Note: Anatomical data is kept in Freesurfer's directory structure

#### Suffixes
Suffixes indicate data type (channels or independent components) & frequency band. Multiple suffixes kept in order of processing steps. Suffixes and frequencies are user-editable.
- `no suffix` – channel timecourses without ICA denoising or time-frequency decomposition (full-spectrum field potentials)
- `c` – channel timecourses denoised by ICA (channel data subtracted by 'noisy' ICs)
- `i` – independent component (IC) timecourses 
- `s` – multiple spectral frequencies (3D matrix, see indexing above)
- `d` – delta band (1-4hz mean)
- `t` – theta band (4-8hz mean)
- `a` – alpha band (8-13hz mean)
- `b` – beta band (8-30hz mean)
- `g` – gamma band (30-60hz mean)
- `h` – high-frequency broadband (60-180hz mean)

For example, denoised channel-space theta activity for subject 22's stroop task would be: `xct_s22_stroop.mat`. Spectral multi-frequency IC activity would be: `xis_s22_stroop.mat`. Corresponding metadata files start with "n" in place of "x" with otherwise the same filename.