## Overview 

Here we will be preprocessing our MEG data. Stages include, but may not be limited to:  
* Artifact correction: "noisy events", blinks, cardiac  
* Paradigm Design (data epoching)  
* Channel and Trial Rejection  
Each MEG run should have its own .fif file. A run may be defined as a single MEG task scan for a single subject, or a single condition within a task for a single subjectsubject within a subject pool. Regardless, all primary file types should be maintained within its own private folder.  
Note: BESA maintains directory links in many places. Moving a primary file will result in significant reproduction troubles, such as the loss of all changes you have made to the file. <b><u>As such, do not change the paths of folders containing MEG data or move fif or other BESA preprocessing files once opened in BESA (exception: .dat, .vmp, .hdr/.img, .tfc, or other endpoint data files;, please ask for clarification if you are unsure about whether or not you can move a file before proceeding; reversing such an action is not always possible).</b></u>

## Understanding Your Data

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_1.jpg">
</p>
<p align="center">
  <em> Figure 1. BESA Window Overview</em>
</p>

A. Gradiometers – These sensors have both a pick-up coil and compensation coil, in a configuration which makes these channels more sensitive to nearby  magnetic field generators while being less sensitive to far-away magnetic field generators. 

B. Magnetometers – These sensors have only a pick-up coil, thus they are sensitive to magnetic field generators regardless of distance. The downside is that they are more noisy than gradiometers because they are more susceptible to distant environmental noise. For more information regarding MEG channels, refer to “MEG – An Introduction to Methods” pages 26-36. 

C. Other channels (non-MEG) – These channels include stimulus and miscellaneous channels. 

D. Tabs to toggle the number and magnitude scale of the non-MEG channels. 

E. Tabs to toggle the number and magnitude scale of magnetometers and gradiometers. 

F. Scroll bar to scroll through the data in the time dimension. 

G. These black dashes mark the location of stimulus or response triggers throughout the data. 

## Loading Data
* Open BESA Research Software > File > Open  
When you open a file for the first time, BESA is going to show two popups: 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_2.jpg">
</p>
<p align="center">
  <em> Figure 2. Loading bar for the MEG event triggers</em>
</p>

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_3.jpg">
</p>
<p align="center">
  <em> Figure 3. Channel and digitized head surface point information</em>
</p>

You should only see Figures 2 and 3 when you open a file for the first time. If you see either of these windows pop up in a later preprocessing step and you don’t know what to do, <b><u>ask a more senior lab member for help. This can be a very bad sign.</b></u> 

On Figure 3 there are some red boxes directing your attention to important pieces of information. Firstly, the green check mark indicates that you have “Good” messages across the board. If this is the first time that you have opened this file, it is “good” that BESA has been able to find the information it needs from the fif file header and has found no existing auxiliary files (i.e., “no file” messages).  If you have completed a certain step in the preprocessing pipeline (for example, coregistration) and this window pops up, make sure the files that you have completed are filled in appropriately. If you see a red X instead of the green check mark on this window when you open a file, or if this window pops up after the first time you have opened the file, <b><u>ask a more senior lab member for help</b></u>. 

The window seen in Figure 3 can be accessed later by going to File > Head Surface Points and Sensors > Load Coordinate Files. Below is the same window for the same subject after the data has had blinks/EKGs removed and has been coregistered to an MRI. 
Note: If you see .pos or .cot files in a fif file directory or in Figure 4 in their respective positions, <b><u>ask someone for help. These files can interfere with beamforming and should be deleted before performing beamforming.</b></u>

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_4.jpg">
</p>
<p align="center">
  <em> Figure 4. Channel and digitized head surface point information <b><u>after preprocessing</b></u></em>
</p>

Before you start preprocessing, it is important that you scroll entirely through a participant’s data. While doing this, you can take note of the file’s general characteristics such as the gestalt number and type of artifacts (e.g., blinks, EKGs, muscle activity, and movement). If you are unsure or think that there is something wrong with a file (e.g., major artifacts or flatlined channels) <b><u>please ask a more senior lab member for help.</b></u>

## File Structure
### Montages
Each participant’s .fif file contains information about the magnetic field strength observed by all 306 channels (204 gradiometers and 102 magnetometers), with a time resolution of 1000 data points per second (1 kHz). By default, BESA displays all 306 channels along with the other non-MEG channels, this is as known as the “Original Recording” montage.  
If you want to change which channels you are seeing on the screen, you can edit the montage by going to Edit > Montage… From here you can select and delete channels that you do not want to be included in your new montage. For example, if you delete the 102 channels ending with the number “1”, you will be creating a new montage with only the 204 gradiometers. 
When creating or switching montages, it is important to realize that no matter which montage BESA is currently showing, all of the recorded channels are present in the data, you just cannot see them currently. However, BESA only performs sensor-level processing on the montage that is selected, so it is important to note which montage is displayed at this step. 
Creating montages with some channels left out is useful when one is interested in restricting a particular analysis to a subset of channels. For example, when we are performing sensor-level statistics, we may want to only perform time-frequency statistical analysis on the gradiometers. 

## Bad/Miscellaneous Channel Exclusion
When examining our data with the “Original Recording” montage, we can see the stimulus and miscellaneous channels represented as the black lines at the bottom (Figure 1C). Since these are not neural data, we need to remove them so that they are not included in our analyses. One way that these channels can be removed is by defining them as “bad channels”: 
* Edit > Bad Channels  
Select and move all channels that do not begin with “MEG”

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_5.jpg">
</p>
<p align="center">
  <em> Figure 5. Removal of Stimulus and Miscellaneous Channels</em>
</p>

## Filtering
BESA allows you to change the filters that are being applied visually to your data by going to: 
* Filters > Edit Filter Settings 
Importantly, changing filter settings in this way does not change your actual data in any way. These filters are <b><u>purely for visualization purposes.</b></u>
A good place to start is to turn off the low and high cutoff filters, and set the notch filter to 60 Hz with a 2 Hz width. This notch filter is to remove the alternating current frequency of the United States electrical grid; if we were in the UK/EU this would be 50 Hz instead.  

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_6.jpg">
</p>
<p align="center">
  <em> Figure 6. Changing filter settings</em>
</p>

## Artifact Rejection: Blinks & EKG
### Methods of Artifact Removal
There are several methods for removing the blink and EKG artifacts. Two common methods that you will see in the literature are independent component analysis (ICA) and signal-space projection (SSP). BESA offers three methods for artifact correction: 1) Adaptive, 2) Surrogate, and 3) SSP. 
To see which method is currently being used for blink and EKG correction, go to * Artifact > Options 
Note: The default method is Adaptive, if you are a summer scholar, please switch to SSP as this will give you the most options down the road. If you are unsure if you should use Adaptive or switch to SSP, <b><u>discuss the options with others in the lab.</b></u>
Note: While Adaptive and SSP correction both have their merits, <b><u>DO NOT USE SURROGATE</b></u>

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_7.jpg">
</p>
<p align="center">
  <em> Figure 7. Artifact Correction Method in BESA</em>
</p>

To read more about the difference between Adaptive and SSP, check out the BESA wiki page on the topic: [Handling Artifacts in BESA](http://wiki.besa.de/index.php?title=Handling_Artifacts_in_BESA). Additionally, SSP is explained clearly and in depth on “MEG – An Introduction to Methods” page 49. 

### SSP-/Adaptive-Based Blink and EKG Rejection 
Note: Not all runs will exhibit appreciable blink and/or EKG artifacts. Therefore, application of blink and EKG correction is not required for each file.  
Both blink and EKG are lower frequency artifacts, as such, it is helpful to set the high cutoff filter to 30 Hz for removing blinks and EKG artifacts. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_8.jpg">
</p>
<p align="center">
  <em> Figure 8. Finding EKG Artifact with and without filters</em>
</p>

### EKG Removal 
While sometimes the EKG artifact can be found in the “Original Recording” montage, it is more apparent when using a specific virtual sensor montage called “Brain_29_Regions_tww”. 
* Montage > User Defined > Brain_29_Regions_tww  

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_9.jpg">
</p>
<p align="center">
  <em> Figure 9. Brain_29_Regions_tww Montage</em>
</p>

* Edit display scales (lower right corner). Recommended 4 seconds because this shortened time scale will “stretch out” the artifact such that it is easier to see and define. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_10.jpg">
</p>
<p align="center">
  <em> Figure 10. EKG artifact on a 4 second timescale</em>
</p>

* A1L channel: regional source in the lower left temporal cortex (best view of cardiac artifact)  
* Highlight the artifact of interest and hit the "m" key. Note the cardiac artifact topography consistent lateral and posterior/inferior of the ear in Figure 11.  

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_11.jpg">
</p>
<p align="center">
  <em> Figure 11. EKG artifact flux map </em>
</p>

If the flux map looks good, it is time to perform a pattern search throughout the file for more instances of similar artifacts.  
* Highlight artifact > Select channel > hit "SAW" button in the top menu. 
  * Note: If you don't see "SAW" as an option, select Search > Uncheck Search, Average, Save Search  
* After the search, there will be an average EKG pattern at the beginning of the current frame. If you scroll, this average EKG will be gone, to see it again go to View > Average Buffers 
* Before removing this artifact we want to be sure that the pattern search did a good job*. To see what “patterns” were tagged and used for the averaging, go to View > Select > *Select the pattern that you just searched for* > OK 
* If the search did well*, meaning that the majority of tagged pattern do look like EKG artifacts, it is time to remove the artifact. 
* Highlight the average artifact on the left > Press "m" to view topography  
  *Perform the correction (Right click > Define Artifact Topography > Check EKG > Press OK). See Figure 12. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_12.jpg">
</p>
<p align="center">
  <em> Figure 12. Defining EKG artifact</em>
</p>

For a review of the overall process, watch this short video. [LINK TO VIDEO]()

How do I know if an artifact search/correction went “well”? 
1. Firstly, before even trying to remove the artifact, scan through the data to make sure that there are enough (i.e., not just a few blinks or EKGs) of the artifact to even remove and that the artifact is pervasive throughout the file. 
2. When you look through the patterns that were found during the SAW search, make sure that the found patterns reflect the underlying artifact that you want to remove. These patterns are being averaged to make the average correction vector, so if they are not really the artifact of interest, you are likely removing neural data. In the latter case, this is a step in the wrong direction. 
3. Once you have defined an artifact, examine the correction vector at the bottom of the screen. Ensure that this vector has a high signal-to-noise such that the artifact topography that you are removing is distinct. Otherwise, you are removing neural data along with the artifact of interest.  
Ultimately, artifact removal is a give and take between trying to remove artifacts while maintaining the integrity of the underlying neurological data. If you are having trouble understanding the process and the tradeoffs, please discuss them with a senior lab member. 
When you perform this correction, be sure to have EKG artifacts on the screen so that you can watch to make sure that they are removed.

## Eye-Blink Removal
Start by returning to the “Original Recording” montage. 
Scroll through the data to find a blink: These artifacts are usually very strong and most apparent in the frontal magnetometers, but they are also present in the gradiometers. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_13.jpg">
</p>
<p align="center">
  <em> Figure 13. Finding blinks in the “Original Recording” montage</em>
</p>

Once you have found a good blink, follow the same pattern searching and artifact removal steps that you did for the EKG artifact. 
When you are done removing artifact(s), delete the tags that were created during the pattern search by going to Tags > Delete All  
<b><u>IMPORTANT</b></u>If you define an artifact (i.e., right-click > define artifact topography, check a box, and hit OK) that you end up not wanting to use, it is not enough to uncheck it and move on. Our batch commands that you will use later in the processing pipeline will turn ALL correction vectors on. As such, you must select a random section of data, right-click > define artifact topography, check the box of the artifact you wish to override, then hit cancel. To double check, reopen the artifact window and see if anything is still there. If this is confusing or you are unsure, ask a more senior lab member for help. 

## Paradigm Setup
Sometimes you will already have a paradigm file designed for your task, and therefore you may not need to edit/create a paradigm but rather open one and apply it to the subject you're actively working on.  
See the paradigm page on the [BESA Wiki Website](http://wiki.besa.de/index.php?title=BESA_Research_ERP_Processing)

### Edit Paradigm
* ERP > Edit Paradigm  
<b>Condition Tab (Figure 14)</b>
    This is where you insert conditions for processing. Name your conditions and set necessary parameters. This step is critical, if you are not using a premade paradigm and you are not entirely sure of what you are doing, ask a more senior lab member to help you set these parameters. A mistake here will affect all later processing steps and result in the need to restart the whole processing pipeline. Even when using a premade paradigm file, it is critical that the paradigm is specific to the files that you have. For example, there are many iterations of tasks that the institute has used for years, sometimes edits are made to the task (e.g., the baseline length is changed), if you use an older paradigm that does not account for the edits made to a paradigm, your project will be messed up and you will have to redo it.

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_14.jpg">
</p>
<p align="center">
  <em> Figure 14. Condition Assignment</em>
</p>

<b>Triggers</b>
* When an MEG scan is being recorded, triggers are inserted into the data file to mark the occurrence of events (Figure 15; e.g., changes on the screen, button presses, etc.). 
* These triggers are useful because they allow us to know when specific events occurred, which is needed to define trials, figure out if a participant correctly performed the task, and calculate reaction time.  
* In short, without triggers, our data would be useless.

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_15.jpg">
</p>
<p align="center">
  <em> Figure 15. Triggers in the data</em>
</p>

<b>Epoch Tab</b> (Figure 16)
* This is where you enter the Averaging Epoch and Baseline Definition parameter values for your task epochs/trials. Once entered, assign to all conditions. This step is critical, if you are not using a premade paradigm and you are not entirely sure of what you are doing, ask a more senior lab member to help you set these parameters. 
* When a stimulus is presented on the screen in the magnetically-shielded room, there is a delay from when the computer sends the image (denoted by the trigger pulse) till the image is actually presented on the screen. To account for this delay during our analyses, we need to enter the delay into BESA as an epoch parameter. The length of this delay can be physically measured using a photodiode. If you don’t know the delay for a task you are using, <b><u>ask a more senior lab member.</b></u>

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_16.jpg">
</p>
<p align="center">
  <em> Figure 16. Epoch Parameters</em>
</p>

<b>Artifact Tab</b> (Figure 17) 
* Set the MAG (Magnetometer) Amplitude and Gradient threshold values to "99999", set the Low Sig value to 64.  
* Note: If you lose trials for having too low of a signal, ask a senior lab member for assistance. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_17.jpg">
</p>
<p align="center">
  <em> Figure 17. Artifact Parameters</em>
</p>

<b>Coherence Tab</b> (Figure 18) 
* This is where you set the time-frequency sampling rate for data analyses, as well as low and high cutoff frequencies for the time-frequency analysis. The time-frequency sampling rate may vary depending on if you need better/worse resolution during analyses in time vs. frequency space.  
* The lower bound of the frequency range is restricted based on the time-frequency resolution (e.g. 2Hz/25ms à 4Hz lower bound; 1Hz/50ms à 2Hz lower bound). 
* There are a variety of reasons that you may want to use one time-frequency resolution vs. another. If, however, you are not entirely sure which time-frequency resolution is best for the task and goals of your current project, <b><u>discuss your options with a more senior lab member.</b></u> 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_18.jpg">
</p>
<p align="center">
  <em> Figure 18. Coherence Parameters</em>
</p>

Note: Once you have a paradigm file that is correct for a specific study/task, you can save it and apply it for all other participant files (Figure 19). Additionally, the code “aux_update_coherence_settings” allows you to change the Coherence Tab settings for many files at once. We will touch on that later. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_19.jpg">
</p>
<p align="center">
  <em> Figure 19. Saving and Loading Paradigm File</em>
</p>

## Artifact Rejection
### Manually

<b>Artifact Tab</b> (Figure 20) 
* Click Start Scan  
  * Note: Artifact scanning can take time, depending on the file type, sampling rate of the file, number of conditions defined, length of epoch, and amount of data.  
  * This step can be run in batch for all files in a project once you have removed the blink and/or cardiac artifacts per file.  We will discuss batch processing more later. For now, it is good to understand the process for a single file. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_20.jpg">
</p>
<p align="center">
  <em> Figure 20. Artifact Scan. Heatmap: Horizontal rows are channels, vertical columns are trials</em>
</p> 

* Identify Bad Channels: Right click on the row/channel > Change Channel Status > Bad (Figure 21) 
  * If a channel is consistently high amplitude across a majority of the trials (i.e., more warm colors), it's likely bad (e.g., trapped flux, near an artifact generating source like a metal dental crown, etc.) and should be removed. Make sure to record the channel you removed, and how many channels that were removed for each scan. If you are confused at this step, <b><u>ask a more senior lab member for help.</b></u> 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_21.jpg">
</p>
<p align="center">
  <em> Figure 21. Bad Channel Exclusion</em>
</p> 

* Identify Trial Amplitude and Gradient Cutoff Thresholds  
  * Each trial and channel pair is assigned values for both amplitude and gradient. 
    * Amplitude = Max amplitude on a given trial in a given sensor. 
    * Gradient = Max slope of the change in amplitude on a given trial in a given sensor.  
* You will work on Amplitude and Gradient independently by having only one or the other selected (see Figure 22). Titrate the values and watch as accepted trial counts change. Imagine titrating to the left and right along a continuum of trials sorted by amplitude, where a majority of trials are under the curve of normal values, and outlier trials are off to the right tail of higher values. You want your amplitude and gradient values to be near the end of the curve/start of the tail.  
* Imagine that you decrease the amplitude threshold by increments of 50 and the remaining accepted trial count changes as is shown in the following table: 

| Variable | | | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Amplitude Threshold  | 1400 | 1350 | 1300 | 1250 | 1200 | 1150 | 1100 | 1050 | 1000 |
| Accepted Trial Count | 120 | 119 | 117 | 116 | 100 | 80 | 40 | 35 | 20 |

* Based on the above table, you would want to choose an amplitude before you start losing large chunks of trials (e.g., 1250). 
* See Figure 23 below for a visualization of the amplitude and gradient distributions for a MEG run: 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_22.jpg">
</p>
<p align="center">
  <em> Figure 22. Bad Trial Exclusion</em>
</p> 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_23.jpg">
</p>
<p align="center">
  <em> Figure 23. Amplitude and Gradient Histograms – From ArtifactScanTool</em>
</p> 

### Semi-automatically

The matlab function "ArtifactScanTool" is a function that allows you to perform channel/trial rejection in a more intuitive and automated manner. The function works by using participant .pdg (i.e., paradigm) files for participants that have already had an artifact scan performed.  
To open the function, open matlab and type ArtifactScanTool("ConditionName"), where ConditionName is the name of the condition of interest that you specified in the condition tab (see Figure 19). 
After running the function, a GUI will appear asking you to select the files of interest.  
* Select the parent folders (i.e., the folders that contain the subjects’ .fif files) for all participants that you would like to process using the function. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_24.jpg">
</p>
<p align="center">
  <em> Figure 24. Selecting participant folders to run the function on</em>
</p> 
 
*  You will then be asked which sensors you would like the function to work with; select GRADs (i.e., gradiometers). 
  * A window will then appear to explain the different methods that you can use to sort and remove channels/trials, mean and median. The default method is mean which will sort channels/trials by mean amplitude or gradient values and exclude channels/trials by standard deviation from the mean. The other method is median which will sort channels/trials by median amplitude or gradient values exclude channels/trials by median absolute deviation (aka MAD). 
* Press OK.
* Select MEAN. 
  * The next window asks you what amplitude and gradient deviation thresholds you would like to use for channel exclusion. Since we have not yet seen the channel/trial heatmap, we don’t know what these thresholds should be initially set as.  
* Therefore, <b><u>leave them as the defaults and press OK. </b></u>

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_25.jpg">
</p>
<p align="center">
  <em> Figure 25. Setting channel deviation cutoff values</em>
</p> 

Four new windows will then appear: a heatmap for gradient values, a heatmap for amplitude values, and a progress report.  
The progress report will tell you if any channels are excluded based on the current deviation thresholds that are being used. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_26.jpg">
</p>
<p align="center">
  <em> Figure 26. Progress report at starting and lowered deviation thresholds</em>
</p> 

The progress report (Figure 26) tells you if any channels will be excluded using the current deviation threshold for amplitude (red box), gradient (yellow box), or for low signal* (blue box), and it displays all channels that will be excluded using the current deviation thresholds (green box). 

Using the ArtifactScanTool, you cannot change the low signal cutoff, if you have any channels excluded due to low signal, <b><u>ask a more senior lab member for assistance.</b></u>

The heatmaps are what we are going to use to decide if there are any channels that should be excluded based on consistently high amplitude or gradient values throughout many trials. 

First, let's look at the amplitude heatmap by expanding it to full screen. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_27.jpg">
</p>
<p align="center">
  <em> Figure 27. Amplitude channel/trial heatmaps</em>
</p> 

The amplitude heatmap figure has three panels: (upper) unscaled channel/trial values, (middle) scaled channel/trial values, and (lower) scaled channel/trial values with excluded channels differentially colored. 

To start, the heatmap is too condensed to see individual channels so you will need to zoom in. 

* Hover your mouse over the sensor numbers (red box in Figure 27) and scroll up until the channel/trial individual blocks are squares and then grab the heatmap by clicking and holding, and then “drag it down” to ensure that the channels at the top are the channels with the highest mean (or median) amplitude values. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_28.jpg">
</p>
<p align="center">
  <em> Figure 28. Amplitude channel/trial scaled heatmap – zoomed in</em>
</p> 

Sometimes the default scaling is not correct and the heatmap is one color (see Figure 28). To fix this, click Edit > Axis Properties > Dropdown arrow in the “COLOR AND STYLING” section > Change the color limits 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_29.jpg">
</p>
<p align="center">
  <em> Figure 29. Editing the heatmap color scale</em>
</p> 

Tips for changing the color scale: If all the heatmap pixels are blue, decrease the upper color limit number. If all the heatmap pixels are red, increase the upper color limit number. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_30.jpg">
</p>
<p align="center">
  <em> Figure 30. Heatmap with edited scaling</em>
</p> 

Now that we have edited the heatmap color scale, we can determine if there are any outlier/bad channels based on amplitude values. If a channel is consistently high amplitude across a majority of the trials (i.e., more warm colors), it's likely bad (e.g., trapped flux, near an artifact generating source like a metal dental crown, etc.) and should be removed. While there appears to be no bad channels in Figure 30, check out Figure 31 for an example of a bad channel. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_31.jpg">
</p>
<p align="center">
  <em> Figure 31. Heatmap with outlier channel</em>
</p> 

After looking for outlier channels in the amplitude heatmap, the same procedure needs to be performed on the gradient heatmap. 

Following the examination of both the amplitude and gradient heatmaps, you will have found no outlier channels, outlier channels in amplitude or gradient, or outlier channels in both. To move forward, we must use the Current Advance window (Figure 32).

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_32.jpg">
</p>
<p align="center">
  <em> Figure 32. Current Advance window</em>
</p> 

* If you found no bad channels, you can just press OK, otherwise type “rev” to be taken back to step 4 where you can edit the amplitude and gradient deviation thresholds.  
  * If you found outlier channel(s) in amplitude but not gradient, lower the amplitude threshold only and vice versa. If you found outliers in both amplitude and gradient, lower both of their thresholds. 
  * Lower the thresholds until the outlier channel(s) are successfully removed.  
  * Sometimes, determining if a channel is an outlier or not can be difficult, if you are having problems please ask a more senior lab member. 

Now that we are done with bad/outlier channel removal, it is time to move on to outlier trial removal. 
A window will pop up explaining the next step will pop up. 
* Press OK. 

The next window (Figure 33A) will ask you if you would like to use automatic or manual trial amplitude and gradient thresholding. Since we have not seen the trial distribution histogram yet, we can’t pick a manual cutoff. 

* Type “auto” and press OK. 
* Leave the deviation cutoff at “3” and press OK (Figure 33B). 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_33.jpg">
</p>
<p align="center">
  <em> Figure 33. Trial amplitude and gradient deviation cutoffs</em>
</p> 

Now a new window will open to show you the trial-wise amplitude and gradient distribution histograms with the cutoffs that you chose along with a Progress Report window that will tell you how many trials this participant has in total (Figure 34; red boxes) and how many trials you will have after applying the amplitude and gradient cutoffs (Figure 34; blue boxes). 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_34.jpg">
</p>
<p align="center">
  <em> Figure 34. Trial amplitude and gradient histograms and progress report</em>
</p> 

Once you see the amplitude and gradient histograms, along with the number of trials that are being removed, you can make a decision about if the deviation cutoff values are correct. Remember, this step is to remove trials that we deem to be artifactual; thus, they should fall far outside of the normal distribution of trials. If you want to revise them, type “rev” in the Trial Advance window (Figure 35), otherwise type “end” and press OK to move on to the final steps. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/preprocessing_35.jpg">
</p>
<p align="center">
  <em> Figure 35. Trial advance window</em>
</p> 

The final popup window will appear and ask you if you would like to finalize the channel and trial cutoffs. You can either finalize the work that you did or type “res” to start over completely on this participant. 

--- 

## Semi-automatically 

The matlab function [ArtifactScanTool](https://github.com/js545/test_wiki/blob/main/code/ArtifactScanTool.m?plain=1#L36-L46) is a function that allows you to perform channel/trial rejection in a more intuitive and automated manner. The function works by using participant .pdg (i.e., paradigm) files for participants that have already had an artifact scan performed.  

To open the function, open matlab and type ArtifactScanTool("ConditionName"), where ConditionName is the name of the condition of interest that you specified in the condition tab (see Figure XX).

```matlab
function ArtifactScanTool(userCondition)
%error('Im undergoing some minor edits. Please check back in 1-2 days :)');
% GET GENERIC PROJECT/SUBJECT/FILE INFO %

% check if user entered anything %
switch nargin
    case 1
        userCondition = userCondition;
    otherwise
        error('You did not enter a condition input argument!');
end
```

After running the function, a Graphical User Interface (GUI) will appear asking you to select the files of interest.  
* Select the parent folders (i.e., the folders that contain the subjects’ .fif files) for all participants that you would like to process using the function. 