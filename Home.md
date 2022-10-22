# Wiki is under construction!

## Setup & usage

### Hardware acceleration
Hardware acceleration is implemented in this preference: 1) [CUDA compiler](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html), 2) [GPU vectorization](https://www.mathworks.com/help/parallel-computing/gpuarray.arrayfun.html), 3) [CPU vectorization](https://www.mathworks.com/help/matlab/matlab_prog/vectorization.html), 4) [threaded GPU parallelization](https://www.mathworks.com/help/parallel-computing/run-matlab-functions-on-a-gpu.html), 5) [threaded CPU parallelization](https://www.mathworks.com/help/parallel-computing/parallel.threadpool.html), and 6) [process-based CPU parallelization](https://www.mathworks.com/help/parallel-computing/choose-between-thread-based-and-process-based-environments.html).

The highest-ranking feasible implementation is used for a given subroutine, resulting in multi-layer acceleration across a routine's function stack.

GPU functionality can be disabled in most routines, as it requires an Nvidia CUDA GPU.

### Filestructure 

#### Git repository
- /bin - compiled binaries
- /deps - source code for included dependencies
- /lib - included libraries
- /src - main source code 
- /user - options & specifications per project (each user must edit)

#### Subject data

Directory structure per subjectID and task: `~/subjectID/task`
- `x[suffix]_s[ID]_[task].mat` – "x" matrices are continuous timecourses across channels or independent components. LFP or single-band data is 2D, while multi-frequency data is 3D. Indexed as: x(frame,channel) | x(frame,component) | x(frame,channel,frequency) | x(frame,component,frequency) 
- `n[suffix]_s[ID]_[task].mat` – "n" structs are metadata for corresponding "x" matrices (e.g. number of channels/components, number of frames, sampling rate, frequency band(s), noisy frames, preprocessing history, subject info).
- `psy_s[ID]_task.mat` - "psy" tables contain task & behavioral data aligned to each frame of "x". Note: resampling makes new "psy" matrices with new sampling rate appended after [suffix], e.g. `nh100_s22_stroop.mat`
- `taskNfo_s[ID]_[task].mat` – "taskNfo" tables contain metadata per trial
- `chNfo_s[ID].mat` – "chNfo" tables contain metadata per channel. `chNfo.bad` is a nested table of bad channel indices. Note: metadata tables for independent components are stored in "n"

Suffixes indicate ICA status and frequency band. Suffix order indicates order of preprocessing. Suffixes and frequencies are user-editable.
- No suffix indicates channel-space data with no time-frequency decomposition 
- `i` – independent components analysis ("x" is in component-space)
- `f` – multi-frequency data ("x" is 3D with third dimension indicating frequency)
- `d` – delta band data (1-4hz)
- `t` – theta band data (4-8hz)
- `a` – alpha band data (8-13hz)
- `b` – beta band data (8-30hz)
- `g` – gamma band data (30-60hz)
- `h` – high-frequency broadband data (60-180hz)

Note: Freesurfer data is kept in Freesurfer's directory structure



## Single-subject pipelines
- [[Single-subject pipeline for intracranial EEG]]

##