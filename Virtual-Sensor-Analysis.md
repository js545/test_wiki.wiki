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
| Evoked | Time- and phase-locked to the onset of the stimulus <br/> ![](https://github.com/js545/test_wiki/blob/main/images/virtual_2a.png) | Somatogating response <br/> ![](https://github.com/js545/test_wiki/blob/main/images/virtual_2b.png) <br/> Spooner et al., 2018 |
| Induced | Frequency-specific and stimulus-related changes in the amplitude/power of the oscillatory activity that are time-locked but not phase-locked to the stimulus <br/> ![](https://github.com/js545/test_wiki/blob/main/images/virtual_3a.png)| Alpha Visual Response <br/> ![](https://github.com/js545/test_wiki/blob/main/images/virtual_3b.png) <br/> Wiesman et al., 2018 |
| Spontaneous | Fluctuations in dendritic currents in the absence of a task that arise from the local summation of instantaneous electrical activity across a neural population in the absence of exogenous or endogenous inputs | Baseline activity <br/> ![](https://github.com/js545/test_wiki/blob/main/images/virtual_4.png) <br/> Spooner et al., 2018|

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

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_14.png">
</p>

* Remember that we chose these virtual sensors from our specific time-frequency bins of interest we used in beamforming; thus, we want to extract the time series of activity in that frequency band rather than looking at all the frequencies. To do this on the Absolute files, run:
```matlab
sourcespace_virtSens_TFA_extract_timeSeries(startFreq,endFreq)
```
  * For example, if your window is from 10-14Hz, enter: 
```matlab
sourcespace_virtSens_TFA_extract_timeSeries(10, 14)
```
* The extracted time series files (*_Timeseries.tfc) will be saved in the “Absolute” folder. Create a new folder within this folder to place these files in. Now we have to select either dominant orientation or vector sum, depending on our dataset. Once this decision is made, go into the new Timeseries folder to run either the dominant orientation scripts or the vector sum scripts. 

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_15.png">
</p>

<b>Reminder</b>: for the Boot Camp data set, we will be using the dominant orientation scripts. 

### Dominant Orientation

* To look at spontaneous activity or absolute responses, go into your “Absolute” folder in MATLAB, then open the “Extracted Timeseries” folder so that your *_Timeseries.tfc files are visible on the left side of the MATLAB window.

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_16.png">
</p>

* Run the function: 
```matlab
sourcespace_virtSens_findDominantOrientation(selection_method, concat)
```

* (See MATLAB Scripts) on the absolute files containing all the *_Timeseries.tfc files. For example, to look at spontaneous activity and the absolute amplitude/poweracross the active period, we will use the following inputs:
```matlab
sourcespace_virtSens_findDominantOrientation('ABSAVG’,'y’)
```
  * Note: The 'y' is optional, but it concatenates the dominant orientation timeseries into a '.txt' file.
* To look at evoked or oscillatory activity during the active period, go into your “Relative” file in MATLAB, then open the “Extracted Timeseries” folder so that your *_Timeseries.tfc files are visible on the left side of the MATLAB window.
* Run the function  sourcespace_virtSens_findDominantOrientation(selection_method,concat) 
(See MATLAB Scripts) on the absolute files containing all the *_Timeseries.tfc files.

* For example, to look at the average increase (i.e., synchronization) in relative amplitude/power across the active period, we will use the following inputs:
```matlab
sourcespace_virtSens_findDominantOrientation('MAXAVG’,'y’)
```

To look at the maximum increase (i.e., synchronization) in relative amplitude/power across the active period, we will use the following inputs:
```matlab
sourcespace_virtSens_findDominantOrientation('PEAKMAX’,'y’)
```

To look at the average decrease (i.e., desynchronization) in relativeamplitude/power across the active period, we will use the following inputs:
```matlab
sourcespace_virtSens_findDominantOrientation('MINAVG’,'y’)
```

### Vector Sum 

<b><u> When running both absolute and relative vector sum functions, you will want to use the ABSOLUTE amplitude/power timeseries TFCs. </b></u>

<b> Absolute </b>

* Go into your “Absolute” folder in MATLAB, then open the “Extracted Timeseries” folder so that your *_Timeseries.tfc files are visible on the left side of the MATLAB window. 
* Run the function: 
```matlab
sourcespace_virtSens_TFA_vectorSum_timeSeries_absolute(average)
```
  * NOTE: input for (average) is either ('y') or ('n'). If you would like a separate file with the mean time series across all participants, enter (‘y’). If you would like to calculate the mean yourself in Excel, enter (‘n’).

* To look at evoked or oscillatory activity during the active period (i.e., the relative time series), stay in the “Extracted Timeseries” folder with the absolute files containing all the *_Timeseries.tfc files.

* Run the function: 
```matlab
sourcespace_virtSens_TFA_vectorSum_timeSeries_relative('n',-500,-450,-50,50)
```

  * In this case, the beginning of the epoch is –500 ms, the beginning of the baseline period is –450 ms, the end of the baseline period is –50 ms, and the time resolution is 50 ms (using a 1 Hz, 50 ms time-frequency resolution).

## Run Statistics

To run statistics and visualize the time series data, we need to import the data into Excel. You can do this by directly copying the data from MATLAB and pasting it into Excel, or you can import the resulting text files into Excel. 

### Copying from MATLAB to Excel

* To run statistics and visualize the time series data, we need to import the data into Excel. You can do this by directly copying the data from MATLAB and pasting it into Excel, or you can import the resulting text files into Excel. 

* Click anywhere within the Editor and click Cntrl A to select all the data and Cntrl C to copy.

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_17.png">
</p>

* Open up an Excel spreadsheet. In the first tab, past the file names in the first column on the left.

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_18.png">
</p>

* Go back to MATLAB, and select the text file containing your absolute time series data.

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_19.png">
</p>

* Click into the text file in the MATLAB Editor and click Cntrl A and Cntrl C to select and copy the data.
* Go back to the Excel spreadsheet and paste the data, starting in cell B2.

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_20.png">
</p>

* Next, we will create the headers which will be each time point across the full epoch in the same increments as our time resolution.
  * In the example shown below, the beginning of the epoch is –500, and the time resolution is 50 ms, so our time points are in increments of 50 ms. In cell B1, we will type –500 (or the beginning of your epoch), and in C1, we will type –450. We can highlight these two cells and place the cursor at the bottom right corner of the highlighted cells until there is a black crosshair. Using the crosshair, drag the series down the first row until you reach the end of the data. This number should be the same number as the end of your epoch.

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_21.png">
</p>

* Insert a column to the right of the file names to create a new variable (e.g., the average absolute power across the baseline period). Create a descriptive name for the new variable (e.g., Absolute_Baseline_Avg_Alpha_InfFrontal). In the row below the new variable name, compute the average of the period of interest using the following formula: =average(SELECT THE CELLS FROM THE BEGINNING TO THE CELL JUST BEFORE THE END OF THE PERIOD OF INTEREST).
  * In the example below, we are using the absolute time series, and thus we are interested in the baseline (i.e., spontaneous) period. The baseline in the example is from –450 ms to –50 ms. However, each time bin extends for 50 ms starting from the time listed in the heading to 50 ms  after that time. Because of this, we are only selecting the cells from –450 ms to –100 ms because the –100 ms bin extends from –100 ms to –50 ms. 
  * Note: If you are using the relative time series, you will only be interested in the active period and not the baseline period. Additionally, because the relative time series values reflect a percent change in power/amplitude from the baseline period, you will want to multiply the average (or minimum/maximum) values by 100. For example: =100*average(ACTIVE PERIOD).
  * Note: If you are using the relative time series, you will only be interested in the active period and not the baseline period. Additionally, because the relative time series values reflect a percent change in power/amplitude from the baseline period, you will want to multiply the average (or minimum/maximum) values by 100. For example: =100*average(ACTIVE PERIOD).

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_22.png">
</p>

* Copy the time period used in the first row, ensuring they are directly under the corresponding values. Then compute the average power/amplitude for the first time point. For relative values, remember to multiply this value by 100. Drag this formula across the time period. 
  * Note: If you have multiple groups, you can add a column that classifies which participants are in 	each group and sort the column by group. Then you can take the average for each time point across all the participants in the group of interest. You can add a line for each group underneath and repeat the process.

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_23.png">
</p>

* To create the line chart to display your time series, select the cell to the left of the averaged series of data for each time point. Then click on the Insert tab at the top, select the line chart option, and select the 2-D Line option. You can then adjust the parameters for the chart (axes titles, legends, etc.) to best visually depict the resulting time series.

<p align="center">  
<img src="https://github.com/js545/test_wiki/blob/main/images/virtual_24.png">
</p>

* Repeat the steps above using the data from the relative timeseries.

### Orientations of Virtual Sensors

The virtual sensors in BESA have two orthogonal orientations that are fixed and do not change according to the data. In other words, the source element in the specified region has two orthogonal orientations, thus providing two times series of activity in orthogonal dimensions. Such orientations can be useful for capturing activity near sulcal/gyral transitions. Some task paradigms have a clearly defined dominant orientation, such as motor and somatosensory tasks. For most higher-order cognitive paradigms (e.g., flanker), we do not typically expect that one orientation will be more dominant over the other orientation, and thus, we would opt to vector sum to the two orientations rather than select the dominant orientation. Depending on the task paradigm, you may go with a dominant orientation or a vector sum (which gets information from both orientations). However, if you vector sum the orientations and see a flat line in one orientation, you can go select the dominant orientation to better represent your data.






