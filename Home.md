**Wiki is under construction!**

Hardware acceleration is implemented in this preference: 1) [CUDA compiler](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html), 2) [GPU vectorization](https://www.mathworks.com/help/parallel-computing/gpuarray.arrayfun.html), 3) [CPU vectorization](https://www.mathworks.com/help/matlab/matlab_prog/vectorization.html), 4) [threaded GPU parallelization](https://www.mathworks.com/help/parallel-computing/run-matlab-functions-on-a-gpu.html), 5) [threaded CPU parallelization](https://www.mathworks.com/help/parallel-computing/parallel.threadpool.html), and 6) [process-based CPU parallelization](https://www.mathworks.com/help/parallel-computing/choose-between-thread-based-and-process-based-environments.html).

The highest-ranking feasible implementation is used for a given subroutine, resulting in multi-layer acceleration across a routine's function stack.

GPU functionality can be disabled in most routines, as it requires an Nvidia CUDA GPU.

## [Setup & usage](https://github.com/kevmtan/electroCUDA/wiki/Setup-&-usage)

## Single-subject pipelines
- [[Single-subject pipeline for intracranial EEG]]
