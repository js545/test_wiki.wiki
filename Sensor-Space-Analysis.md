## Overview
The objective of sensor space analysis is to find time-frequency windows for source reconstruction. The sensor level data contains a timeseries, one for each sensor (i.e., 306 timeseries total), which can be decomposed into a time-frequency representation (one per sensor). A time-frequency representation expands the sensor level timeseries (one-dimension: time) into two-dimensions: time and frequency. This allows us to examine frequency specific oscillatory activity (e.g., theta, alpha, beta), which reflects different types of cognitive processes at rest and during tasks. The resulting spectral power estimates are normalized by calculating the percent change in power relative to the baseline time period, for each frequency bin. Time-frequency windows of interest are then identified in a two-stage procedure, correcting for multiple comparisons. These windows are then used for source imaging. 

## Time-Frequency Analysis
This portion of the analysis can be done manually for each subject, or it can be done automatically through batch scripting <b>!!!!(see Batching – Sensor Space Analysis).</b> For the purposes of illustration, we will start with the manual process and create a time-frequency convolution (TFC) that will be used later to statistically determine significant windows for source reconstruction.  

### Manually

* Open BESA 
* Select Montage > User-Defined > Gradiometers Only (Figure 1) 
  * NOTE: only the sensors shown on the screen (defined by the montage) will be processed. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_1.png">
</p>
<p align="center">
  <em> Figure 1: Image of Montage Selection</em>
</p>

* ERP > Edit Paradigm > Coherence Tab (Figure 2) 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_2.png">
</p>
<p align="center">
  <em> Figure 2: Coherence Tab</em>
</p>

Note: The parameters in the Coherence tab (Figure 2) should have been set when you applied a paradigm file to each subject’s data (see Preprocessing section). However, it's important to double check the time-frequency sampling rate and low/high frequency cutoff values because BESA may sometimes reset the Coherence parameters.  
* Click on the “Target Condition” box (Figure 2). Here, you will specify which conditions will be analyzed. 
* The “frequency and time sampling tab” relates to the temporal and spectral resolution of your time-frequency analysis. For instance, selecting 2.0Hz, 25ms as the option will decompose each epoch/trial into discrete bins of a fixed sampling resolution. Each of these bins (in this case, containing data for 25ms and 2Hz of data) is filled with the power value following complex demodulation (Kovach and Gander 2016; Papp and Ktonas 1977) which is a time-frequency decomposition method. 
* When all of the settings have been entered and double-checked, click “Start Time-Frequency Analysis” 
  * When the time-frequency calculation is complete, a new window will pop up with a Time-Frequency Spectrogram for each sensor (Figure 3). Note, if a subject had a specific sensor marked as “bad”, a plot will be missing for that sensor. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_3.png">
</p>
<p align="center">
  <em> Figure 3: Image of Time-Frequency Analysis Sensor Spectrogram Array</em>
</p>

Note: There are multiple data formats that we can output from this step (Figure 4), including 1) amplitude or power and 2) relative (change from baseline period) or absolute (non-normalized). Amplitude is the mean strength of the oscillation and power is the amplitude squared. In order to identify oscillatory neural responses, it is generally necessary to normalize the amplitude/power measurements in each participant using a pre-stimulus or pre-movement baseline period. The output of this normalization is typically referred to as the “relative” amplitude/power.  

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_4.png">
</p>
<p align="center">
  <em> Figure 4: Image of Amplitude-Power-Relative-Absolute Options</em>
</p>

Note: Let's go ahead and save all combinations possible: Absolute Amplitude, Relative Amplitude, Absolute Power, Relative Power. Please ask your mentor and more senior members of the lab for a better understanding of absolute vs. relative and power vs. amplitude, and how your selection may vary by study.  

* File > Export to ASCII 

### Batching

Now that we have walked through the process of computing spectrograms on an individual participant, we will proceed with batch processing to repeat these steps automatically on the remaining participants. 

* Prior to running the time-frequency analysis, make sure that “update_coherence” script is run, AND check that coherence settings are uniform across participants. If the analysis does not finish running through all participants, or if there is an error during analysis, you should rerun the “update_coherence” script on your sample.   
* Open BESA 
* Process > Batch Scripts 
See [master_besa_batches UPDATE LINK](http://172.17.4.154/diconlabwiki/master_besa_batches) for a Sensor Space Analysis BESA batch.


















