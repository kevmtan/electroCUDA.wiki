## Development environment
Ubuntu 22.04, Matlab 2022b & CUDA 11.8 running on AMD Epyc Milan 24c/48t, Nvidia RTX3060 12gb & DDR4 ECC RAM 256gb. Default electroCUDA settings are optimized for the above environment, adjust accordingly.

Linux kernel [6.0+](https://arstechnica.com/gadgets/2022/10/linux-6-0-arrives-with-support-for-newer-chips-core-fixes-and-oddities/) is highly recommended for newer AMD & Intel processors (linux users only).

## Dependencies

### Included dependencies
Remove packages that you already have from [`~/electroCUDA/deps`](https://github.com/kevmtan/electroCUDA/tree/master/deps) and set paths for existing installs
- [CUDAICA](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3395116/) - Infomax ICA on GPUs. Precompiled binaries included but you should [recompile on your machine](https://github.com/aojeda/misc_scripts/blob/master/install_cudaica.md) for hardware optimizations, especially on Intel systems (**requires Nvidia CUDA GPU**)
- [AMICA](https://doi.org/10.1016/j.neuroimage.2018.08.001) - robust & quasi-nonstationary ICA with adaptive mixtures, better than Infomax but slow (CPU only, working on CUDA implementation)
- [NoiseTools](http://audition.ens.fr/adc/NoiseTools/) - EEG preprocessing tools
- [Zapline Plus](https://pubmed.ncbi.nlm.nih.gov/35278015/) - adaptive powerline denoising
- [Artifact Subspace Reconstruction (ASR)](https://doi.org/10.1109/embc.2018.8512547) - adaptive nonstationary denoising of field potential recordings
- [iELVis](https://doi.org/10.1016/j.jneumeth.2017.01.022) - anatomical preprocessing for intracranial electrodes
- [ImaGIN](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5819872/) - only includes modified bad channel classifier, **do not remove**. This is independent of prior ImaGIN installs. **Need to train on your machine** using provided training data, see [`~/electroCUDA/lib/imaGIN`](https://github.com/kevmtan/electroCUDA/blob/master/lib/ImaGIN_KT/ec_setup_ImaGIN.m)

### Excluded dependencies
These have to be installed yourself and are not included in repository. 

All dependencies are free & open-source except MATLAB and CUDA. MATLAB is paid software (free for most higher-ed institutions & easily found on bittorrent), while CUDA is exclusive to Nvidia CUDA GPUs. I hope to go all-open source in the future by switching to [Julia](https://julialang.org/), but it currently doesn't have Matlab's extensive libraries. Python & R are currently out of the question since their vector/matrix operations are too slow... Matlab & Julia are top dogs in terms of vector/matrix FLOPS in my experience.

- [MATLAB](https://www.mathworks.com/products/matlab.html) - required for everything (sorry!)
    - Statistics & Machine Learning Toolbox
    - Signal Processing Toolbox
    - Wavelet Toolbox
    - Parallel Computing Toolbox
- [CUDA](https://developer.nvidia.com/about-cuda) - required for GPU acceleration (you need a Nvidia CUDA GPU!)
- [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki) - required for anatomical preprocessing
- [EEGLAB](https://sccn.ucsd.edu/eeglab/index.php) - required for ASR & import/export between electroCUDA & EEGLAB formats
- [NeuralAct](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5580037/) - required for projecting intracranial activity directly onto cortical surfaces (e.g. forward model for intracranial electrodes)
- [GRAMM](https://doi.org/10.21105/joss.00568) - statistical data visualizer, not yet required but will be soon


## Filestructure 

### Git repository
- /bin - compiled binaries
- /deps - included dependencies
- /lib - included libraries
- /src - main source code 
- /user - options & specifications per project (each user must edit)

### Subject data

Files within `~/subjectID/task`:
- `x[suffix]_s[ID]_[task].mat` – "x" matrices contain continuous timecourses for each channel or independent component. Field potential & single-band data is 2D while spectral (multi-freq) data is 3D:
    - Indexing: `x(frame,channel)` `x(frame,component)` `x(frame,channel,frequency)` `x(frame,component,frequency)`
- `n[suffix]_s[ID]_[task].mat` – "n" structs contain metadata for corresponding "x" matrices
- `chNfo_s[ID].mat` – "chNfo" tables contain metadata per channel. `chNfo.bad` is a nested table of bad channel metrics. NOTE: independent component metadata stored in `n.icNfo`
- `psy_s[ID]_[task].mat` - "psy" tables contain task & behavioral data aligned to each frame of "x". Note: resampling from original sampling rate creates a resampled "psy" table; new sampling rate appended in filename, e.g. `psy100_s22_stroop.mat`
- `taskNfo_s[ID]_[task].mat` – "taskNfo" tables contain metadata per trial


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

For example, denoised channel timecourses of theta activity for subject 22's stroop task would be: `xct_s22_stroop.mat`. Spectral (multi-freq) IC timecourses: `xis_s22_stroop.mat`. Corresponding metadata files start with "n" in place of "x" with otherwise the same filename.

Note: Anatomical data is kept in Freesurfer's directory structure