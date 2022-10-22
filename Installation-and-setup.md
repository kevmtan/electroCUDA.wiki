## Dependencies

### Included dependencies
You can remove packages that you already have from `~/electroCUDA/deps`
- CUDAICA - CUDA implementation of Infomax ICA. You should recompile on your machine to optimize for GPU/CPU/etc
- NoiseTools - EEG preprocessing tools
- iElvis - anatomical preprocessing for intracranial electrodes
- ImaGIN - only includes bad channel classifier. Need to train on your computer using provided training data, see `~/electroCUDA/lib/imaGIN`
- NeuralAct - projects intracranial electrode activity onto Freesurfer cortical meshes
- GRAMM - statistical data visualizer

### Excluded dependencies
- Matlab - required for everything
- CUDA - required for GPU acceleration
- Freesurfer - required for anatomical preprocessing
- EEGLAB - required for ASR


## Filestructure 

### Git repository
- /bin - compiled binaries
- /deps - included dependencies
- /lib - included libraries
- /src - main source code 
- /user - options & specifications per project (each user must edit)

### Subject data

Files within `~/subjectID/task`:
- `x[suffix]_s[ID]_[task].mat` – "x" matrices contain continuous timecourses for each channel or independent component. Field potential & single-band data is 2D while multi-frequency data is 3D:
    - Indexing: `x(frame,channel)` `x(frame,component)` `x(frame,channel,frequency)` `x(frame,component,frequency)`
- `n[suffix]_s[ID]_[task].mat` – "n" structs contain metadata for corresponding "x" matrices
- `chNfo_s[ID].mat` – "chNfo" tables contain metadata per channel. `chNfo.bad` is a nested table of bad channel metrics. NOTE: independent component metadata stored in `n.icNfo`
- `psy_s[ID]_[task].mat` - "psy" tables contain task & behavioral data aligned to each frame of "x". Note: resampling from original sampling rate creates a resampled "psy" table; new sampling rate appended in filename, e.g. `psy100_s22_stroop.mat`
- `taskNfo_s[ID]_[task].mat` – "taskNfo" tables contain metadata per trial


Suffixes indicate data type (channels or independent components) & frequency band. Multiple suffixes are in order of processing steps. Suffixes and frequencies are user-editable.
- `no suffix` – channel data without ICA denoising or time-frequency decomposition (full-spectrum field potentials)
- `c` – channel data after removal of noise ICs ("x" contains channel timecourses denoised by ICA)
- `i` – ICA data ("x" contains IC timecourses)
- `f` – multi-frequency ("x" is 3D, see indexing above)
- `d` – delta band (1-4hz)
- `t` – theta band (4-8hz)
- `a` – alpha band (8-13hz)
- `b` – beta band (8-30hz)
- `g` – gamma band (30-60hz)
- `h` – high-frequency broadband (60-180hz)

For example, multi-frequency IC timecourses for subject 22's stroop task would be: `xif_s22_stroop.mat`. Channel timecourses of cleaned theta activity would be: `xct_s22_stroop.mat`. Corresponding metadata files start with "n" in place of "x" with otherwise the same filename.

Note: Anatomical data is kept in Freesurfer's directory structure