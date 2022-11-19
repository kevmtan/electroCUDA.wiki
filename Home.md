**⚠️ &nbsp; Code not yet validated or peer-reviewed for general use**
<br> **⚠️ &nbsp; Wiki is under construction**

ElectroCUDA development has been focused on human intracranial electrophysiology, particularly high-density ECoG & SEEG recordings. However, algorithms are meant to be broadly applicable for any multichannel field potential recordings (LFPs/EEG/MEG/etc).

ElectroCUDA has been used on nearly every millimeter of the cortical surface, alongside many subcortical regions. This was made possible by generous access to large neurosurgical datasets from [Stanford Medical Center](https://med.stanford.edu/neurology.html) & [Beijing Tiantan Hospital](https://cbtn.org/institutions/beijing-tiantan-hospital-neurosurgery-center-beijing-china). Code has also been used for several dozen scalp EEG subjects (healthy undergraduates) from [Carnegie Mellon University](https://www.cmu.edu/ni/index.html). Nevertheless, much more work & validation is needed before I can recommend this for general use. 


Algorithms have been developed & tested using data from over 100 neurosurgical patients, along with a few dozen scalp EEG subjects. (128~256 electrodes per subject). As such, electroCUDA has been used on nearly every millimeter of the cortical surface, alongside many subcortical regions.

See [Tan et al., 2022](https://doi.org/10.1038/s41467-022-29510-2) for the first peer-reviewed paper using electroCUDA (albiet an extremely early version).

## Design principles

[Robust](https://en.wikipedia.org/wiki/Robust_statistics) statistical & signal processing principles are central to electroCUDA. This mitigates noise, outliers & overfitting while improving SNR, feature extraction, statistical inference & hypothesis testing.

[Open science](https://science.nasa.gov/open-science-overview) principles are followed by electroCUDA and its dependencies, with the exception of Matlab & CUDA. I hope to go fully open-source by switching to [Julia](https://julialang.org/) as it matures.

[Modular programming](https://en.wikipedia.org/wiki/Modular_programming) principles improve electroCUDA's performance & external interoperability. Many functions can be mix-and-matched with other ephysio packages with minimal editing (caution: may reduce validity & performance). Routines use modular call stacks with layered hardware acceleration involving some combination of: [compiled CUDA binaries](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html), [GPU vectorization](https://www.mathworks.com/help/parallel-computing/gpuarray.arrayfun.html), [CPU vectorization](https://www.mathworks.com/help/matlab/matlab_prog/vectorization.html), [CPU thread parallelization](https://www.mathworks.com/help/parallel-computing/parallel.threadpool.html) & [CPU process parallelization](https://www.mathworks.com/help/parallel-computing/choose-between-thread-based-and-process-based-environments.html).

## Setup and usage
- Main page: [*Setup and usage*](https://github.com/kevmtan/electroCUDA/wiki/1.-Setup-and-usage)

Code is compute-intensive & designed for workstations or HPC nodes (higher-end gaming PCs might suffice). GPU acceleration can be disabled in most functions as it requires an Nvidia CUDA GPU.

## Preprocessing pipelines
- [*Intracranial EEG preprocessing*](https://github.com/kevmtan/electroCUDA/wiki/2a.-Intracranial-EEG-preprocessing)
- [*Scalp EEG preprocessing*](https://github.com/kevmtan/electroCUDA/wiki/2b.-Scalp-EEG-preprocessing)

## Single-subject analyses
- [*Intracranial EEG single-subject analyses*](https://github.com/kevmtan/electroCUDA/wiki/3a.-Intracranial-EEG-single-subject-analyses)

## Group analyses
- [*Intracranial EEG group analyses*](https://github.com/kevmtan/electroCUDA/wiki/4a.-Intracranial-EEG-group-analyses)

## Visualization 
- Main page: [*Visualization*](https://github.com/kevmtan/electroCUDA/wiki/5.-Visualization)

Currently documented are functions for plotting cortical meshes, electrodes, and summary statistics. More to come.


## Acknowledgements

electroCUDA uses lots of code, algorithmic concepts, or data from the following colleagues. I owe them many thanks:

- **Stanford – [Laboratory of Behavioral and Cognitive Neuroscience](https://med.stanford.edu/parvizi-lab.html)**
    - [Pedro Pinhiero-Chagas](https://pinheirochagas.com/), [Amy Daitch](https://scholar.google.com/citations?hl=en&user=ywGnBx8AAAAJ) & [Josef Parvizi](https://profiles.stanford.edu/josef-parvizi)

- **Carnegie Mellon – [TarrLab](https://sites.google.com/andrew.cmu.edu/tarrlab/)**
    - [Ying Yang](https://scholar.google.com/citations?user=_yDpJ2MAAAAJ), [Daniel Leeds](http://www.cs.cmu.edu/~dleeds/), [John Pyles](https://psych.uw.edu/people/9200), Kegan Landfair & [Michael Tarr](https://sites.google.com/andrew.cmu.edu/tarrlab/people/michael-j-tarr)

- **UCSD – [Schwartz Center for Computational Neuroscience](https://sccn.ucsd.edu/)**
    - [Jason Palmer](https://sccn.ucsd.edu/~jason/), [Makoto Miyakoshi](https://sccn.ucsd.edu/wiki/Makoto%27s_preprocessing_pipeline) & EEGLAB team

- **École normale supérieure – [Laboratoire des Systèmes Perceptifs](https://lsp.dec.ens.fr/fr)**
    - [Alain de Cheveigné](http://audition.ens.fr/adc/) & NoiseTools team

### Funding
This work was supported by National Science Foundation Graduate Research Fellowship DGE-1650604 and Department of Defense Grant 13RSA281.

## Legal

electroCUDA is free and open-source under GNU GPL 3.0

This code is for research purposes only and is not intended for clinical or medical use.

Use this code at your own risk. Users assume full responsibility for any eventuality related to this content.

USE AND DISTRIBUTION OF THIS SOFTWARE MAY BE SUBJECT TO UNIVERSITY OF CALIFORNIA INTELLECTUAL PROPERTY RIGHTS AND UNITED STATES MANDATES FOR FEDERALLY-FUNDED RESEARCH.

THE CONTENT HEREIN IS PROVIDED "AS IS" WITHOUT ANY EXPRESS OR IMPLIED WARRANTIES. IN NO EVENT SHALL THE AUTHORS AND CONTRIBUTORS OF CONTENT HEREIN BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY OR CONSEQUENTIAL DAMAGES AND/OR ADVERSE OUTCOMES RELATED IN ANY WAY TO THE USE OF THIS CONTENT. ANY USE OF THIS CONTENT IMPLIES ACCEPTANCE OF THESE TERMS.