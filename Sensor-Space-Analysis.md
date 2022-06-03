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
See [master_besa_batches](https://github.com/js545/test_wiki/blob/main/sensor-space-analysis#batch) for a Sensor Space Analysis BESA batch.

## Organize and Process TFC Files

Once the batch process has completed, you should have the files containing the time-frequency transform data (.tfc) for each participant. 
Note: First, check all of your .tfc files to ensure they all have the same parameters (e.g. number of frequencies). An easy way to check this is by gathering all of them into one folder (see below), and checking that the file size for each .tfc is relatively close (e.g. 7000-8000kb). If one is very different (e.g. 3000 vs. 7000kb), you will likely need to double check the Coherence settings in ERP window, and re-run TFC for the odd files. Here, we will work with all Absolute Power .TFC files.

* Copy all Absolute Power .TFC files from each subject’s directory and place them into one group TFC folder. This will allow you to modify these files easily in matlab. 

See [master_matlab_scripts UPDATE LINK](http://172.17.4.154/diconlabwiki/master_matlab_scripts) for Sensor Space Analysis script *

As a reminder, we removed bad sensors in BESA separately for each participant. Because of this, each participant’s file will may have a different number of sensors. As you will see later on, we run statistics on each sensor across all participants, so if there is a sensor missing in one or more people, our statistical model will not run. In other words, we need the same sensors in all participants in order to run our sensor-level analyses.  

* To do this, run 'sensorspace_remove_stray_channels_TFC.m' in matlab. Select the TFC files for all the participants that you plan to include in this analysis (in the group TFC folder you created in the previous step). This matlab script will go through all of the files, and only retain the sensors that are marked as “good” across all participants. Thus, each participant’s file will have the same sensors. Again, this is necessary so that we can compute valid statistics on the TFC file data across participants. After this script runs, there will be a new .TFC file with the 'genmtg' tag added to the file name for each TFC file in the group TFC folder – these are the files that contain the sensors that were available across the full sample.  
* Copy all new 'genmtg' .TFC files into a new separate folder. Again, this will make it easier to work with the files in matlab.  

See [master_matlab_scripts UPDATE LINK](http://172.17.4.154/diconlabwiki/master_matlab_scripts) for Sensor Space Analysis script * 

* Next, run the 'sensorspace_TFA_artificialBaseline.m' script in matlab. This will make a TFC file that contains the average amplitude/power during the baseline period across each frequency step in the whole spectrogram with the same temporal resolution as the original TFC file. This information will be used to determine the extent to which the power changes across the trial epoch. 

* Copy all new baseline .TFC files into a new separate folder 

Note: We need to place a .elp file inside of both the folder containing your 'genmtg' TFC files, and the folder containing their respective baseline TFC files. The .elp file contains the location information for all MEG sensors. To get an .elp file: 

* Open any subject file in BESA 
* Select the montage containing all sensors you want for this analysis: Select Montage > User-Defined 
* File > Head Surface Points and Sensors > Save Electrode File for Current Montage

### Statistical Comparison of TFC Files

Now let’s statistically compare the active period using our 'genmtg' TFC files against our baseline TFC files.  

* Open BESA Statistics and click “Start New t-Test Project

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_5.png">
</p>
<p align="center">
  <em> Figure 5: Image of BESA Stats Window</em>
</p>

* Select TFC > ERP/ERF > MEG 
Note: This will be a two-tailed, paired sample t-test (Figure 6) because for each genmtg file, we have one baseline and one active genmtg file. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_6.png">
</p>
<p align="center">
  <em> Figure 6: Image of BESA Stats Options Panel 1</em>
</p>


* Load all genmtg files under condition 1, and label them (Figure 7) 
* Load all baseline files under condition 2, and label them (Figure 7) 
* This will test if the frequency power (contained in the genmtg files) is statistically different from the baseline power (contained in the baseline files). In other words, this tests if the power changes as the result of our task. 
Note: The .elp file will not show up, BESA only searches for .TFC files, however the .elp will be used by BESA in the background. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_7.png">
</p>
<p align="center">
  <em> Figure 7: Image of BESA Stats TFC files loaded side-by-side</em>
</p>

* Run Preliminary test. This step computes the uncorrected t-values (between genmtg and baseline) for each data point in the TFC files (time, frequency, and sensor). 
* The preliminary test computes the statistically significant clusters prior to correction for multiple comparisons. We then set our options for permutation testing, which is one of the many ways we can control for the number of statistical tests we are running. The options commonly used for this stage of statistical testing are as follows (Figure 8) - number of permutations (10,000), alpha threshold (we initially use a more liberal threshold (alpha = 0.05) at the sensor level and adjust as needed), and distance threshold (4 cm) which allows for neighboring data to be considered as the same cluster. These options specify how we want to  compute a permuted significance threshold. In short, a permuted significance threshold is calculated by randomly shuffling the data and then calculating the corresponding t-value *10,000* times to create a distribution of t-values. We then use this distribution as our threshold for significance in the actual data. Then, the top and bottom 2.5% cut-offs serve as the positive and negative values at which a t-value is significant (thus p<.05).   

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_8.png">
</p>
<p align="center">
  <em> Figure 8: Image of BESA Stats Preliminary Test Result. For each sensor shown on the head montage, there is a difference (shown in the two plots at the bottom) across each time and frequency point.</em>
</p>

* Click Next and Run Statistics 

Note: Significant sensor tests will appear in the results list on the right panel (Figure 9), and will be marked with a bold, colored star, and sorted by significance. TFC spectrogram values are in the following units: 1) Absolute Amplitude = 10pT/(cm*Hz). 2) Absolute Power = (10pT/(cm*Hz))2, 3) Relative Amplitude AND Power = %. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_9.png">
</p>
<p align="center">
  <em> Figure 9: Image of BESA Stats Test Result. For each sensor shown on the head montage, there is a t-value representing the difference across each time and frequency point.</em>
</p>

### Determining Time-Frequency Bins

* <b><u><i>This is a critical step in the data processing pipeline and it is recommended that you consult with your mentor and senior MEG scientists.</b></u></i> A misstep here will cost you lots of time. First, identify the significant time frequency responses (see above). Second, visually examine spectrograms showing this response to determine the precise bins of interest for later processing (i.e. beamforming windows of interest). Briefly, examine sensors in locations where you would expect a significant time-frequency response based on the experimental design and your variables of interest. For example, in a visual paradigm one would expect robust responses in the visual occipital cortices, while in a motor paradigm one would expect major responses in the precentral gyrus area (Figures 10-11). That said, note that the bins identified as significant will inform you on other responses of interest, especially those in association (e.g., prefrontal) cortices. You should click around to multiple sensors to give the best idea of when your significant time-frequency bins start and stop. 

* Use the Current Frequency and Current Latency navigation controls in the right bottom corner panel to move the crosshair around the spectrogram (Figure 11). 

Note: Write down where you want each window to start and stop in the time and frequency domains. This should be done for each time-frequency component of interest.  

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_10.png">
</p>
<p align="center">
  <em> Figure 10: Image of BESA Stats Spectrogram displays</em>
</p>

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_11.png">
</p>
<p align="center">
  <em> Figure 11: Image of BESA Stats TFC Window of Interest</em>
</p>

Note: You can better play with spectrogram color scheme by changing the display from difference to t-values 

## Batching

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/sensor_batch.png">
</p>
<p align="center">
  <em> Batching</em>
</p>














