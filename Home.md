!!! -- Wiki is under construction --- !!!

## Design principles

[Robust](https://en.wikipedia.org/wiki/Robust_statistics) statistical & signal processing principles are central to electroCUDA. This mitigates outliers & overfitting while improving SNR, feature extraction, statistical inference & hypothesis testing.

[Open science](https://science.nasa.gov/open-science-overview) principles are used by electroCUDA and its dependencies, with the exception of Matlab & CUDA. I hope to go fully open-source by switching to [Julia](https://julialang.org/) as it matures. Python & R are currently out of the question – can't compete with the [FLOPS](https://en.wikipedia.org/wiki/FLOPS) of Matlab or Julia (sounds sacrilegious [but it's true](https://tobydriscoll.net/blog/matlab-vs.-julia-vs.-python/)).

[Modular programming](https://en.wikipedia.org/wiki/Modular_programming) principles improve electroCUDA's performance & interoperability with other electrophysiology packages. Routines use modular call stacks with layered hardware acceleration, implemented in this preference: 1) [CUDA compiler](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html), 2) [GPU vectorization](https://www.mathworks.com/help/parallel-computing/gpuarray.arrayfun.html), 3) [CPU vectorization](https://www.mathworks.com/help/matlab/matlab_prog/vectorization.html), 4) [GPU parallelization](https://www.mathworks.com/help/parallel-computing/run-matlab-functions-on-a-gpu.html), 5) [CPU threaded parallelization](https://www.mathworks.com/help/parallel-computing/parallel.threadpool.html), and 6) [CPU process parallelization](https://www.mathworks.com/help/parallel-computing/choose-between-thread-based-and-process-based-environments.html). Many electroCUDA functions can be mix-and-matched with other ephysio packages with minimal editing, though this can reduce performance.

## Setup and usage
- See main page: *[[Setup and usage]]*

electroCUDA is intended for workstations or HPC nodes. For better performance, run Matlab without IDE `matlab -nodisplay` or use the [Matlab compiler](https://www.mathworks.com/products/compiler.html). Matlab IDE is the best & worst feature of Matlab: amazing for visualization, editing & debugging but can be a huge performance bottleneck.

GPU functionality can be disabled in most routines as it requires an Nvidia CUDA GPU.

## Preprocessing pipelines
- [[Preprocessing for intracranial EEG]]

## Single-subject analyses

### Summary statistics
The function [ec_summaryStats_sbjCh](https://github.com/kevmtan/electroCUDA/blob/master/src/stats/ec_summaryStats_sbjCh.m) calculates summary statistics and single-trial timecourses across individual channels or ICs. This can be done for field potentials, continuous spectra, discrete spectral bands, or any combination thereof.

## Group analyses

## Visualization 
- See main page: [[Visualization]]

Currently documented are functions for plotting cortical meshes, electrodes, and summary statistics. More to come.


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

THE CONTENT HEREIN IS PROVIDED "AS IS" WITHOUT ANY EXPRESS OR IMPLIED WARRANTIES. IN NO EVENT SHALL THE AUTHORS AND CONTRIBUTORS OF CONTENT HEREIN BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY OR CONSEQUENTIAL DAMAGES OR ADVERSE OUTCOMES RELATED IN ANY WAY TO THE USE OF THIS CONTENT. ANY USE OF THE CONTENT HEREIN IMPLIES ACCEPTANCE OF THESE TERMS.