## Overview
Peak-voxel virtual sensor analyses (e.g., time series analyses) enable one to compute the time course of brain activity from any voxel in the brain. We call it a “virtual sensor” analysis because it is the estimate of what activity would look like if you had a sensor within the brain tissue. To estimate the peak voxel time series, the virtual sensor is computed by applying the sensor weighting matrix derived through the forward solution computation) to the preprocessed signal vector. In other words, we take the preprocessed data from all the sensors and apply a weighting matrix to derive the estimated electrical signal time series at this location in the brain (Figure 1). Thus, this analysis yields an electrical time series for the specific coordinate in source space.

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_1.png">
</p>
<p align="center">
  <em> Figure 1. The lead field matrix and forward solution.</em>
</p>

## Virtual Sensor Versus Peak Voxel

Why do virtual sensor analyses? 
Virtual sensors can provide us with more temporal and frequency information compared to pseudo-ts, because pseudo-t values are essentially the change in power over a specified time-frequency window..Thus, virtual sensor time series analyses allow us to look outside of the specified time-frequency window so we can look at a variety of responses including:

| Response / Activity Type | Definition | Example |
| --- | --- | --- |
| Evoked | | |
| Induced | | |
| Spontaneous | | |

## How to Conduct a Virtual Sensor Analysis

Using a peak voxel of interest, you will produce a TFC for the specified peak voxel, and then you will extract the time series from that voxel location's TFC.

The voxel of interest may be identified in your original beamforming images or from a whole-brain statistical contrast.

Virtual sensor time series values are in the following units:
* Absolute Amplitude = nanoamp meters (nAm) 
* Absolute Power = nanoamp meters (nAm2) 
* Relative Amplitude AND Power = % difference from the specified baseline 	period

## Virtual Sensor Montage (MTG) Creation

### Manually

* Open any subject's data in BESA.
* Highlight anywhere in the data.
* Right click > Source Analysis > Click "Source Analysis"

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_5.png">
</p>

* Double click anywhere on the head (this places a dipole source).

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_6.png">
</p>

* Right click on the source and select "Convert to Regional Source".
* Enter the Talairach coordinates of the peak voxel to move the regional source to your region of interest (ROI). There are many possible coordinate systems that BESA allows you to use. Make sure that “Talaraich” is selected as your coordinate system by clicking the highlighted button on the left until it says “Talairach” prior to putting in your coordinates.

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_7.png">
</p>

* File > Save Source Montage As. Make sure to include the coordinates in the MTG file name.
* Repeat this process for each peak of interest by deleting your current regional source and then creating a new source (steps 4-8). Keep in mind that you must delete other sources and only have one virtual sensor per montage. BESA does not consider multiple sources as independent, so any computations with multiple sources will not give you the “raw” amount of power in each peak voxel (but rather will account for the other voxel in its computations).

Once you have all of your individual virtual sensor montages, you can use this montage to create a TFC just as you did in sensor-space (i.e., select the montage of interest and perform a TF analysis on each condition; see below).

### Batching the Process

<b> Example Batches </b>

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_8.png">
</p>

### Virtual Sensor Batch Steps

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_9.png">
</p>

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_10.png">
</p>

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_11.png">
</p>

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_12.png">
</p>

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_13.png">
</p>

## Extract Time Series

So far, each participant that was included in the batch has a file for each source and condition (if applicable) that has two TFCs: one for each of the two orthogonal virtual sensor orientations. Depending on your project, you will either use the combination of both of these orientations (Vector Sum) or only one (Dominant Orientation). If you are unsure of which to use, please ask someone that is familiar with the advantages/disadvantages of both. For the Boot Camp data set, we will be using the dominant orientation.

### Extract Timeseries for Both Orientations

* Move your absolute and relative virtual sensor TFC files into a common folder within your project folder that is labeled with the source of interest

* Remember that we chose these virtual sensors from our specific time-frequency bins of interest we used in beamforming; thus, we want to extract the time series of activity in that frequency band rather than looking at all the frequencies. To do this on the Absolute files, run:
```matlab
sourcespace_virtSens_TFA_extract_timeSeries(startFreq,endFreq)
```




