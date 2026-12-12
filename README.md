# Reed-Aerophone-FDTD
GPU-accelerated FDTD simulation of reed aerophones. The numerical model incorporates:
* Nonlinear contact dynamics of a reed
* Nonlinear flow of air into an aerophone bore following Bernoulli's principle
* Solution of Webster's horn equation for an aerophone bore with varying cross-section
* Non-iterative and energy-conserving implementation by energy quadratization

An implementation targeting the GPU (`c/main.cu`) achieves real-time simulation of 256 parallel reed-bore models using an Nvidia RTX 5080.

* `python/`: Python implementation (not real-time)
    * `cone_ir.*`: Impulse response of a conical bore
    * `reed_demo.*`: Demo of complex reed-bore interactions (jumping between harmonics)
    * `multiphonics.*`: Demo of complex reed-bore interactions (multiphonic behavior)
* `c/`: C implementations
    * `main.c`: Real-time C implementation targeting the CPU (build using the included Makefile)
    * `main.cu`: Real-time C/CUDA implementation targeting the GPU (must be built using a machine with the CUDA toolkit installed)
    * `cpu.mp3`: Demo of the code in `main.c`
    * `cuda_9_minor.mp3`: Demo of the code in `main.cu`, simulating 9 parallel pipes roughly tuned to a minor chord
    * `cuda_256.mp3`: Demo of the code in `main.cu`, simulating 256 parallel pipes

