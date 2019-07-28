# Project Outline

<img src="https://user-images.githubusercontent.com/5963793/61595385-90099e80-abc4-11e9-8b09-8193b1f4e286.png" width="600">

Diagram of the planned additions to the data analysis pipeline for NWB:N 2.0 integration. Blue: C++, orange: MATLAB, purple: python.

Neuropixels are recorded using [spikeGLX](https://billkarsh.github.io/SpikeGLX/). This results in proprietary binary files that are fed into [Kilosort2](https://github.com/MouseLand/Kilosort2) for off-line spike sorting. Kilosort outputs the data as .mat files, which are then manually inspected using [phy](https://github.com/cortex-lab/phy) for curation. You then use custom scripts in MATLAB to synchronize the processed neural data with the behavioral events. Finally, this data is fed to [Spikes](https://github.com/cortex-lab/spikes) for common analyses.

## Part One
NWB:N integration will be accomplished by building a custom python program to convert from the output of the synchronization step to NWB:N 2.0. This will allow the lab to archive and share processed data in NWB:N 2.0 will facilitate development of tools that work directly with NWB:N 2.0 files, and will allow the lab to access the growing set of tools emerging in the community that work directly with NWB:N 2.0 files. We will demonstrate the usage of these tools for neuropixel data.
- [x] create python project (giocomo-lab-to-nwb)
- [x] load .mat file into python
- [ ] create NWB file
  - [x] create GUI for user to input general experiment metadata before running file conversion
  - [ ] create README with GUI photo
  - [ ] conversion options:
    - [ ] GUI
    - [ ] single .mat file
    - [ ] batch convert .mat files
  - [ ] integrate contents from GUI into NWB file
  - [x] trial information
  - [x] virtual position data
  - [x] physical position data
  - [ ] electrode information
    - [x] initial electrode information from .mat file
    - [ ] update x and y coordinates with surgical implant location
  - [x] lick information
  - [ ] Units table for manually-adjusted units (clusters)
    - [x] initial cluster information from .mat file
    - [ ] go through updates on [change dims for Units waveform #1008](https://github.com/NeurodataWithoutBorders/pynwb/pull/1008) 
  - [ ] Units table for automatically-sorted units (spike_templates)
  - [ ] insert whitening matrix into NWB file
  - [ ] incorporate "tempScalingAmps" vector into Units table for automatically-sorted units 
  - [ ] validate NWB file
- [ ] create final version of metadata documentation
- [ ] add metadata documentation to wiki
- [ ] update [Jupyter widget](https://github.com/NeurodataWithoutBorders/nwb-jupyter-widgets) for visualizing spikes vs time 

## Part Two
Build a custom MATLAB interface that allows you to load NWB:N files directly into Spikes. Spikes will load NWB:N files into the same in-memory objects as the lab currently uses. This will allow the lab to analyze NWB:N files with the same workflow that they currently use. We will attempt to work with the spikes development team to incorporate this tool directly into their repository and demonstrate usage of these tools on NWB:N data.
- [ ] obtain sample code of how Giocomo lab uses their standard .mat file with Spikes. Spikes documentation leads me to believe it takes .npy files, so I would like to see what the Giocomo lab does to work in their synchronized .mat file into Spikes.
- [ ] Load .nwb file into spikes
  - [ ] Read .nwb into MATLAB and convert back into the variables in the workspace that are read by spikes:
    - [ ] lickt, lickx
    - [ ] post, posx
    - [ ] sp
    - [ ] trial
    - [ ] trial_gain
    - [ ] trial contrast
  - [ ] Make a wrapper function that will check filetype of lfpFilename in [memmapfile](https://github.com/bendichter/spikes/blob/master/analysis/lfpBandPower.m) (.dat or .nwb) and if:
    - [ ] .dat - continue loading data into mmf variable as orginally done
    - [ ] .nwb - use hdf5's memmap capabilities to lazy-read data from .nwb into mmf variable

## Part Three
Create a PR for matnwb [here](https://github.com/NeurodataWithoutBorders/matnwb/tree/master/%2Bcontrib) adding conversion tools for SpikeGLX.
- [ ] Convert voltage series recordings
- [ ] add test
- [ ] add demo



