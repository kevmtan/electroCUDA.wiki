!!! -- Wiki is under construction --- !!!

## [[Setup and usage]]
- Main page: *[[Setup and usage]]*

Hardware acceleration is implemented in this preference: 1) [CUDA compiler](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html), 2) [GPU vectorization](https://www.mathworks.com/help/parallel-computing/gpuarray.arrayfun.html), 3) [CPU vectorization](https://www.mathworks.com/help/matlab/matlab_prog/vectorization.html), 4) [threaded GPU parallelization](https://www.mathworks.com/help/parallel-computing/run-matlab-functions-on-a-gpu.html), 5) [threaded CPU parallelization](https://www.mathworks.com/help/parallel-computing/parallel.threadpool.html), and 6) [process-based CPU parallelization](https://www.mathworks.com/help/parallel-computing/choose-between-thread-based-and-process-based-environments.html).

The highest-ranking feasible implementation is used for a given subroutine, resulting in multi-layer acceleration across a routine's function stack.

GPU functionality can be disabled in most routines as it requires an Nvidia CUDA GPU.

## Preprocessing pipelines
- [[Preprocessing for intracranial EEG]]

## Single-subject analyses

### Summary statistics
The function [ec_summaryStats_sbjCh](https://github.com/kevmtan/electroCUDA/blob/master/src/stats/ec_summaryStats_sbjCh.m) calculates summary statistics and single-trial timecourses across individual channels or ICs. This can be done for field potentials, continuous spectra, discrete spectral bands, or any combination thereof.

## Group analyses

## Visualization 

### Cortical meshes and electrodes
The function [ec_plotCortex](https://github.com/kevmtan/electroCUDA/blob/master/src/plot/ec_plotCortex.m) plots native or template cortical reconstructions from any hemisphere and angle. Electrodes and ICs can be overlaid with the `d` input: a table containing coordinates/vertices and other data for each electrode. Missing fields in `d` are filled with default values. The size, color & border of each electrode can be modified in `d`. For example, you can plot activations or IC weights across an electrode montage. 

### Summary statistics
The function [ec_summaryStats_sbjCh](https://github.com/kevmtan/electroCUDA/blob/master/src/stats/ec_summaryStats_sbjCh.m) plots summary statistics and single-trial timecourses across individual channels or ICs. The location of each electrode is displayed on each subject's native cortex. For ICs, the entire electrode montage is plotted on each subject's native cortical surface, colored by z-scored IC weights. The electrode with highest covariance for a given IC is highlighted with a green border. 


## Acknowledgements

### Code contributors
electroCUDA uses lots of code or algorithmic concepts from the following colleagues, to whom I owe many many thanks. 

- **Stanford - [Laboratory of Behavioral and Cognitive Neuroscience](https://med.stanford.edu/parvizi-lab.html)**
    - [Pedro Pinhiero-Chagas](https://pinheirochagas.com/), [Amy Daitch](https://scholar.google.com/citations?hl=en&user=ywGnBx8AAAAJ), Clara Sava-Segal, Serdar Akkol

- **UCSD - [Schwartz Center for Computational Neuroscience](https://sccn.ucsd.edu/)**
    - [Jason Palmer](https://sccn.ucsd.edu/~jason/), [Makoto Miyakoshi](https://sccn.ucsd.edu/wiki/Makoto%27s_preprocessing_pipeline) & EEGLAB team

- **École normale supérieure - [Laboratoire des Systèmes Perceptifs](https://lsp.dec.ens.fr/fr)**
    - [Alain de Cheveigné](http://audition.ens.fr/adc/) & NoiseTools team

- **Carnegie Mellon - [TarrLab](https://sites.google.com/andrew.cmu.edu/tarrlab/)**
    - [Ying Yang](https://scholar.google.com/citations?user=_yDpJ2MAAAAJ), Kegan Landfair, [Daniel Leeds](http://www.cs.cmu.edu/~dleeds/)

### Funding
This work was supported by National Science Foundation Graduate Research Fellowship DGE-1650604

## Legal

electroCUDA is free and open-source under GNU GPL 3.0

This code is for research purposes only and is not intended for clinical or medical use.

Use this code at your own risk. Users assume full responsibility for any eventuality related to the use of content herein. The author of this repository makes no guarantees related to content herein.

USE AND DISTRIBUTION OF THIS SOFTWARE UNDER GENERAL PUBLIC LICENSE (GNU GPLv3) IS FULLY COMPLIANT WITH UNITED STATES MANDATES FOR FEDERALLY-FUNDED RESEARCH AND UNIVERSITY OF CALIFORNIA INTELLECTUAL PROPERTY POLICY.

THE CONTENT OF THIS REPOSITORY IS PROVIDED "AS IS" WITHOUT ANY EXPRESS OR IMPLIED WARRANTIES. IN NO EVENT SHALL THE AUTHORS AND CONTRIBUTORS OF CONTENT HEREIN BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY OR CONSEQUENTIAL DAMAGES OR ADVERSE OUTCOMES RELATED IN ANY WAY TO THE USE OF THIS CONTENT. ANY USE OF THE CONTENT HEREIN IMPLIES ACCEPTANCE OF THESE TERMS.