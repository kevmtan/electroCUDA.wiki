!!! -- Wiki is under construction --- !!!

## [[Installation and setup]]
- Main page: *[[installation and setup]]*

Hardware acceleration is implemented in this preference: 1) [CUDA compiler](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html), 2) [GPU vectorization](https://www.mathworks.com/help/parallel-computing/gpuarray.arrayfun.html), 3) [CPU vectorization](https://www.mathworks.com/help/matlab/matlab_prog/vectorization.html), 4) [threaded GPU parallelization](https://www.mathworks.com/help/parallel-computing/run-matlab-functions-on-a-gpu.html), 5) [threaded CPU parallelization](https://www.mathworks.com/help/parallel-computing/parallel.threadpool.html), and 6) [process-based CPU parallelization](https://www.mathworks.com/help/parallel-computing/choose-between-thread-based-and-process-based-environments.html).

The highest-ranking feasible implementation is used for a given subroutine, resulting in multi-layer acceleration across a routine's function stack.

GPU functionality can be disabled in most routines, as it requires an Nvidia CUDA GPU.

## Preprocessing pipelines
- [[Preprocessing for intracranial EEG]]

## Single-subject analyses

## Group analyses

## Visualization 

## Acknowledgements

### Code contributors
electroCUDA uses lots of code & algorithmic concepts from the following colleagues:

- **Stanford - [Laboratory of Behavioral and Cognitive Neuroscience](https://med.stanford.edu/parvizi-lab.html)**
    - [Pedro Pinhiero-Chagas](https://pinheirochagas.com/), Amy Daitch, Clara Sava-Segal, Serdar Akkol

- **UCSD - [Schwartz Center for Computational Neuroscience](https://sccn.ucsd.edu/)**
    - [Jason Palmer](https://sccn.ucsd.edu/~jason/), [Makoto Miyakoshi](https://sccn.ucsd.edu/wiki/Makoto%27s_preprocessing_pipeline), EEGLAB team

- **École normale supérieure - [Laboratoire des Systèmes Perceptifs](http://iec-lsp.ens.fr/)**
    - [Alain de Cheveigné](http://audition.ens.fr/adc/) & NoiseTools team

- **Carnegie Mellon - [TarrLab](https://sites.google.com/andrew.cmu.edu/tarrlab/)**
    - Ying Yang, Kegan Landfair, Daniel Leeds

### Funding
I am grateful for public financial support from the United States. This work was supported by National Science Foundation Graduate Research Fellowship DGE-1650604

## Legal

electroCUDA is free and open-source under GNU GPLv3. Distribution and use of this software under GNU GPL is fully compliant with United States federal mandates and University of California intellectual property policy.

Terms of use
This code is intended for research purposes only and is not for clinical or medical use.

Use this code at your own risk. Users assume full responsibility for any eventuality related to the use of content in this repository. The author of this respository makes no guarantees related to the content herein.

The content of this repository is provided "as is" without any express or implied warranties. In no event shall the authors and contributors of content herein be liable for any direct, indirect, incidental, special, exemplary or consequential damages or adverse outcomes related in any way to the use of this content. Any use of the content herein implies acceptance of these terms.

