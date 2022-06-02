## Overview

### Step 1 Source Estimation via Beamforming  

Source space analysis allows us to bring the data from sensor space to source space (i.e., brain space). One way that we do that is by <b><i>beamforming</b></i>, which enables one to image the neural origin of neuromagnetic fields detected at the sensor level. There are a collection of different source imaging techniques; we mostly use a beamforming approach in our analyses. This process will output source maps (.dat, .vmp) of activity for further processing. 
* <b><i>Beamforming</b></i>: There are an infinite number of source activity patterns that can possibly generate the exact same sensor-level responses (inverse problem). But, a beamformer is an adaptive spatial filtering technique that estimates the neural source of neuromagnetic activity. It will apply weights to each voxel in the brain relative to each sensor to produce a three-dimensional spatial distribution of the power of the neuronal sources, which can then be overlaid onto a structural image of the subject’s brain. 

### Step 2 Whole Brain Analysis

* Step 2a. Visualization with Neuroelf
  * NeuroElf is a visualization software at its core. It allows you to load volume images (structural scans, functional maps) to visualize neural activation, visualize beamforming results for individual neural outliers, overlay them (assuming they're registered in the same space), and apply statistical thresholding on functional maps. 

* Step 2b. Statistics with NII (pronounced: nifti) or VMP Wizard 
  * NII Wizard (short for Nifti-Wizard) or VMP Wizard allows us to statistically compare and visualize our functional image maps (whole brain images) that result from beamforming (or other processing schemes resulting in whole brain functional maps). If you have saved your beamforming files as .vmp files, the native space at which the functional data is represented is 1 x 1 x 1 mm, although note that the data is over-sampled and the true precision is coarser than 1 x 1 x 1 mm. If you have saved your beamforming files as .dat, the native space at which the data was computed is at a resolution of 4 x 4 x 4 mm. Files saved as .dat will need to be converted to .nii files. If you are working with .vmp files you will be using VMP Wizard; if you are working with .nii files you will be using NII Wizard. NII Wizard functions are described below; since the package is a derivative of VMP Wizard, much of the same information holds for both interfaces. If you run into trouble with any of these steps, please ask for help!

## Step 1 Source Estimation via Beamforming

Before you can beamform, you must compute a TFC (yes, again).

Computing a TFC:
* ERP > Edit Paradigm > Coherence > Select Target Condition > Start Time-Frequency Analysis (Figure 1) 
* Make sure frequency, time sampling, and low/high frequency cutoffs are correct (under settings box & coherence tab; Figure 1).

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_1.png">
</p>
<p align="center">
  <em> Figure 1. Image of BESA start TFC</em>
</p>

* After the process completes, a 2D plot of all the spectrograms will appear on the screen.  In these plots, time is on x-axis and frequency is on the y-axis. Blue represents a decrease in power (or amplitude) relative to the baseline, while red reflects an increase relative to baseline (Figure 2). 














