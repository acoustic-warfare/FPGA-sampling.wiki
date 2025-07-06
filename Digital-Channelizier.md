:warning: DISCLAIMER: This project have changed a lot over the years, therefore some documentation is old and outdated. This is the most recent documentation available (as of summer 2025) and if there are differences compared to other parts of the repo, please treat this as the source of truth.

This page is dedicate to briefly explain the digital channelizers and the current state of the repo. The channelizers are are implemented to lower the data rate by selecting only part of the acoustic spectrum. Two versions are available, one time domain band-pass filter implementation and another that works in the frequency domain. The recommended version is the FFT implementation because of higher resolution and overall better design. :1st_place_medal: 

The band-pass subband channelizer is available in the branch: [legacy_bandpass_channelizer](https://github.com/acoustic-warfare/FPGA-sampling/tree/legacy_bandpass_channelizer) 

The FFT channelizer is available in the main branch: [main](https://github.com/acoustic-warfare/FPGA-sampling)

Some block diagrams of the channelizer architectures are found under: [block diagrams etc.](https://github.com/acoustic-warfare/FPGA-sampling/tree/main/doc/diagrams_exjobb)


General get started info:
To build the project make sure to install all the software, when this is done the activation script should pass without warnings or errors. Then simply write: build, in the terminal. 

To build the simulated array, simply write build --simulated array in the terminal. 

Simulations are executed using: run_test --wave tb_aw_top (example for running tb_aw_top)
