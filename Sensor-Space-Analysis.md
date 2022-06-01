## Overview
The objective of sensor space analysis is to find time-frequency windows for source reconstruction. The sensor level data contains a timeseries, one for each sensor (i.e., 306 timeseries total), which can be decomposed into a time-frequency representation (one per sensor). A time-frequency representation expands the sensor level timeseries (one-dimension: time) into two-dimensions: time and frequency. This allows us to examine frequency specific oscillatory activity (e.g., theta, alpha, beta), which reflects different types of cognitive processes at rest and during tasks. The resulting spectral power estimates are normalized by calculating the percent change in power relative to the baseline time period, for each frequency bin. Time-frequency windows of interest are then identified in a two-stage procedure, correcting for multiple comparisons. These windows are then used for source imaging. 

## Time-Frequency Analysis
This portion of the analysis can be done manually for each subject, or it can be done automatically through batch scripting <b>!!!!(see Batching – Sensor Space Analysis).</b> For the purposes of illustration, we will start with the manual process and create a time-frequency convolution (TFC) that will be used later to statistically determine significant windows for source reconstruction.  

### Manually

* Open BESA 
* Select Montage > User-Defined > Gradiometers Only (Figure 1) 
  * NOTE: only the sensors shown on the screen (defined by the montage) will be processed. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_1.jpg">
</p>
<p align="center">
  <em> Figure 1: Image of Montage Selection</em>
</p>












