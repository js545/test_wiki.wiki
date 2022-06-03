## Overview

### Step 1 Source Estimation via Beamforming  

Source space analysis allows us to bring the data from sensor space to source space (i.e., brain space). One way that we do that is by beamforming*, which enables one to image the neural origin of neuromagnetic fields detected at the sensor level. There are a collection of different source imaging techniques; we mostly use a beamforming approach in our analyses. This process will output source maps (.dat, .vmp) of activity for further processing.
* Some of you may be aware of the so-called electromagnetic inverse problem, which basically captures the fact there are an infinite number of source activity patterns that could possibly generate the  same sensor-level responses. Beamforming approaches the problem slightly differently by taking more of a brute force approach. Essentially, it uses a collection of spatial filters to estimate the neural source of neuromagnetic activity at each source element. For each voxel in the brain, it applies weights per sensor to produce an amplitude value. Each voxel is computed independently and ultimately this produces a three-dimensional spatial distribution of the power of the neuronal sources, which can then be overlaid onto a structural image of the subject’s brain.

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

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_2.png">
</p>
<p align="center">
  <em> Figure 2. (top) Image of BESA running TFC; (bottom) Completed BESA TFC </em>
</p>

* On one of the spectrogram plots, right click or click and drag to the right to show options (Figure 3).
* Click on the “Image...” option, and a pop-up will appear (Fig. 4).
* Add your target window and baseline reference window into the parameters, as well as your frequency range for your window (Fig. 4).

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_3.png">
</p>
<p align="center">
  <em> Figure 3. Image of BESA Spectrogram Image option.</em>
</p>

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_4.png">
</p>
<p align="center">
  <em> Figure 4. BESA Imaging Parameters</em>
</p>

* Click Go, and it will calculate the cross spectral density (Fig. 5) 
  * <b><i>Note: The length of the target window in milliseconds must be equal to the baseline length and visa-versa.</b></i>
  * <b><i>Note: When beamforming by hand, select gradiometers in the main page after the TFC loads. </b></i>








