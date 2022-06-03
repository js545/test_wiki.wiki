## Step 1 - Source Estimation via Beamforming  

* Source space analysis allows us to bring the data from sensor space to source space (i.e., brain space). One way that we do that is by beamforming*, which enables one to image the neural origin of neuromagnetic fields detected at the sensor level. There are a collection of different source imaging techniques; we mostly use a beamforming approach in our analyses. This process will output source maps (.dat, .vmp) of activity for further processing.
  * Some of you may be aware of the so-called electromagnetic inverse problem, which basically captures the fact there are an infinite number of source activity patterns that could possibly generate the  same sensor-level responses. Beamforming approaches the problem slightly differently by taking more of a brute force approach. Essentially, it uses a collection of spatial filters to estimate the neural source of neuromagnetic activity at each source element. For each voxel in the brain, it applies weights per sensor to produce an amplitude value. Each voxel is computed independently and ultimately this produces a three-dimensional spatial distribution of the power of the neuronal sources, which can then be overlaid onto a structural image of the subject’s brain.

Before you can beamform, you must compute a TFC (yes, again).

### Computing a TFC:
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

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_5.png">
</p>
<p align="center">
  <em> Figure 5. Ensure to the “Grd” button on the main BESA Research page before you begin to beamform</em>
</p>

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_6.png">
</p>
<p align="center">
  <em> Figure 6. Image of BESA running the beamformer. The buttons in the toolbar can be used to locate the cluster of voxels containing the highest power/amplitude, and the scale buttons can be used to increase or decrease the signal intensity.</em>
</p>

### Converting to NII file type
In order to visualize these maps in our current software, .dat files derived from BESA must first be transformed into .nii files using the sourcespace_wholebrain_convert_DAT2NII   (hyperlink here) function in Matlab.

## Step 2 – Whole Brain Analysis

<u>2a. Visualization with NeuroElf </u>
NeuroElf is a visualization software at its core. It allows you to load volume images (structural scans, functional maps) to visualize neural response patterns, visualize beamforming results for individual neural outliers, overlay them (assuming they're registered in the same space), and apply statistical thresholding on functional maps.

<u>2b. Statistics with NII (short for nifti) or VMP Wizard</u>
NII Wizard (short for Nifti-Wizard) or VMP Wizard allows us to statistically compare and visualize our functional image maps (whole brain images) that result from beamforming (or other processing schemes resulting in whole brain functional maps). If you have saved your beamforming files as .vmp files, the native space at which the functional data is represented is 1 x 1 x 1 mm, although note that the data is over-sampled and the true precision is coarser than 1 x 1 x 1 mm. If you have saved your beamforming files as .dat, the native space at which the data was computed is at a resolution of 4 x 4 x 4 mm. Files saved as .dat will need to be converted to .nii files. If you are working with .vmp files you will be using VMP Wizard; if you are working with .nii files you will be using NII Wizard. NII Wizard functions are described below; since the package is a derivative of VMP Wizard, much of the same information holds for both interfaces. If you run into trouble with any of these steps, please ask for help! 

### 2a. Visualization with NeuroElf

Before performing statistical analysis on your source images, you will need to examine the beamformer images for potential outliers. Combing for outliers is difficult to get the hand of, so please <b><i>ask for help while you’re learning</b></i>. Neural outliers can be visualized using neuroelf and/or the Nifti Outlier Review (sourcespace_wholebrain_nifti_outlier_review, hyperlink here) tool in Matlab. 

Because of the computation involved in beamforming, it is important to note that every voxel in the brain in every map has a value. Thus, thresholding these maps can drastically change what the visualization looks like, especially important to note for NII file types since they open to a standard threshold (i.e., 3 to 8). VMPs on the other hand, open up thresholded, which helps you get a feel for the range of values (and high points) in your images. 

To approximate the thresholding in VMPs to NIIs, the previously mentioned outlier review tool has quartile columns in the text output that approximate those native cutoff values (columns 3 and 4). When looking for outliers, you are trying to exclude artifactual data. We exclude beamformer images that have  high values (a general rule of thumb for most tasks is to at least look over images with high threshold cutoffs of 100 or more by default) and by the signal distribution. Generally, we expect the distribution of peaks throughout the image to look Gaussian (normally distributed), with a peak and some fall off in all directions from that peak. When the distribution looks like striping (Fig. 9) or alternating red/blue in non-Gaussian stripes, or other non-physiological activity is apparent, we may exclude these images. 

<b><i><u>This process is decidedly a learned one, you must get experience in identifying these images with others before you are easily able to identify them on your own. Ask for help with this process, it takes a lot of practice to make these determinations.</b></i></u>

<u>Instructions for visualization</u>
* Open Matlab
* Enter “neuroelf” (Fig. 6)

<u>Loading a Slicing Object // Structural MRI Scan</u> (Fig. 6)
* File > Open > Select an appropriate MRI scan
  * Note: The brain image you use will depend on what space your functional data is registered to. Data processed in BESA is by default in Talairach space. The default scan loaded into Neuroelf is a collin** brain registered to MNI space.
    * Click the red X next to the collin** brain filename to remove it
  * Note: For working with BESA images, we will load the lab’s MNI_SAG_TAL.nii (whole brain and skull) or the lab’s MNI_SAG_TAL_skullstripped.nii (whole brain only)

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_7.png">
</p>
<p align="center">
  <em> Figure 7. Neuroelf - Neuroelf open with the MNI_SAG_TAL_skullstripped.nii whole brain image loaded.</em>
</p>

<u>Loading a functional map</u> (Fig. 7)

* If you're loading a .vmp image, you can simply use File > Open
* If you're loading a .nii image, you must use File > Open file as stats
  * Note: If you use this, a pop-up box will require you to input the type of source map (Stats type) and the Degrees of freedom. Enter “t” for Stats type, and “0” for degrees of freedom.
* Neuroelf’s default is visualization of statistical source maps, so when loading any files it will ask you to set the statistical parameters (type of statistical test and degrees of freedom). Individual participants’ source images are pseudo-t maps, as they are maps of one-sample t-tests, per voxel, comparing neural activity during the active period of a trial to the neural activity during the baseline period of a trial. They are “pseudo-t” and not “t” because trials are treated as participants in the calculation, as well as other slight differences. Thus, the values should be understood as mapping amplitude differences between active and baseline periods.

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_8.png">
</p>
<p align="center">
  <em> Figure 8. Neuroelf - Neuroelf open with source map image loaded.</em>
</p>

* Thresholds: Setting the threshold is a way to mask out activity values below the lower bound. Any activity value above the upper bound will become the same color (Fig. 8).
* If you have a statistical map (comparing two groups, for example) you can use the p-value dropdown, as long as there are “real” degrees of freedom entered in. 
  * Once this is done, Neuroelf will compute the activity value relating to that statistical map (I.e., t-value, correlation-value, F-value, etc), significant at the designated p-value. Then, you can adjust your thresholds accordingly to mask out the statistical values below your lowest threshold.

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_9.png">
</p>
<p align="center">
  <em> Figure 9. Neuroelf - Thresholds</em>
</p>

<i> Determining Outliers </u>

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_10.png">
</p>
<p align="center">
  <em> Figure 10. Outlier visualization with Neuroelf</em>
</p>

### Statistics with NII (short for nifti) or VMP Wizard
Open the software
* In Matlab, enter: NII_Wizard
  * NII Wizard (Fig. 10) is an in-house statistical software (care of Dr. Alex Wiesman, previous doctoral student in DICoN lab) that allows us to do basic voxel-wise statistics on our NII files. To do these basic transformations and statistics, .dat files (derived from BESA) must first be transformed into .nii files using the sourcespace_wholebrain_convert_DAT2NII (hyperlink here) function. We will be using this statistical package jointly with a free, open-source visualization software called <i>neuroelf</i>

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_11.png">
</p>
<p align="center">
  <em> Figure 11. NII Wizard</em>
</p>

* If you are working with .vmp files, then you will use VMP Wizard. 
  * In Matlab, enter: VMP_Wizard 
  * The following instructions and explanations will apply to VMP Wizard, just note that instead of using .nii files, you will be working with .vmp files. 

The Buttons! 
* To load in files: “Add NIIs” (Fig. 11) 
  * Pop-up prompt to multiselect nii files to add to the window 
    * All files will be loaded to the “G1 Name” column. To move these files for stats,etc., highlight these files, then using the left/right arrows next to the columns to move them to neighboring columns accordingly 
    * To load a single nii file, must use the “Add Single NII” button or the program will error out 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_12.png">
</p>
<p align="center">
  <em> Figure 12. NII Wizard – Add NIIs</em>
</p>

* To remove files from the interface: “Delete NIIs” (Fig. 12) 
  * This will always remove highlighted files from “G1 Name” column ONLY, so if you would like to delete all of your files, you must move all files to the “G1 Name” column, and highlight them, before clicking “Delete NIIs” 
  * Sometimes buggy (ex/ if you don’t delete the last file in the “G1 Name” column—will make the “G1 Name” column disappear), just close and reopen NII Wizard and reload files to continue. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_13.png">
</p>
<p align="center">
  <em> Figure 13. NII Wizard – Delete NIIs</em>
</p>

* Working within the interface: “Move Up”/”Move Down”, “Rename NII”, “Save NII” (Fig. 13) 
  * The functionality of each button depends on which files you have highlighted (only does any chosen operation on selected files). 
  * “Move Up”/”Move Down” will reorder the files (but only the highlighted file(s) in the “G1 Name” column) 
    * This button is important for things like paired t-tests, where files need to be specified in order across the “G1 Name” and “G2 Name” columns. 
  * “Rename NII” will allow you to rename the highlighted file in the “G1 Name” column (not super useful since you will not change the original file name outside of the program, but it is available to make things short-hand in the interface if needed/desired) 
  * “Save NII” will save a list of NII files 
    * This may not be as necessary early in your processing, as you are able to multi-select and load NII directly into neuroelf (visualization software) without making a list, but this function can be helpful for statistically organizing output, or combining a list of files from many different folders. 
      * E.g. if you are working with a large set of files, but would like to group files into sub-sets for further statistical analysis, this can be used to quickly load in these smaller groups of files. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_14.png">
</p>
<p align="center">
  <em> Figure 14. Move Up, Move Down, Rename NII, Save NII</em>
</p>

* Averaging files: “Average” (Fig. 14) 
  * “Average” will make a single NII file that represents the voxel-by-voxel average of all the files included 
  * Again, this only works on the highlighted files in the “G1 Name” column 
  * This will prompt a save box to save the newly averaged NII file, so name it well! 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_15.png">
</p>
<p align="center">
  <em> Figure 15. Average Files</em>
</p>

* Other averaging/transformation functions: “Ind Avg”, “Avg G1-G2", “Ind Subtract” (Fig. 15) 
  * “Ind Avg” averages multiple NII files per person across the G columns (must be lined up appropriately and all columns files highlighted) 
    * Useful for multiple time bins (ex/ encoding/maintenance in WM) 
      * For example, if each participant has multiple source image files (I.e., three source image files, corresponding to 0 – 400ms, 400 – 800 ms, and 900 – 1200 ms) you can average across all of them to look at each participant's average neural activity across the entire time course (I.e., 0 – 1200 ms). 
    * This will prompt you to save the average of the files within a folder, and the default file name will save with the G1 files’ name with an appended “_IndAvg” at the end. 
  * Similarly “Ind Subtract” subtracts multiple NII files per person across columns G1 and G2 (must be lined up appropriately and each columns files highlighted) 
    * Useful for condition differences (I.e., “Flanker effect” maps computing the difference in neural activity exhibited during Incongruent conditions vs congruent conditions) 
    * Will prompt for save folder and save with the G1 files’ names with an appended “_IndSub” 
    * “AvgG1-G2” button similarly does the subtraction, then averages across those newly made files! 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_16.png">
</p>
<p align="center">
  <em> Figure 16. Individual average, Average G1-G2, Individual subtract</em>
</p>

Statistics! 
* ANOVA (Fig. 16) 
  * One-way or between-subjects ONLY! (e.g., HAND vs HIV vs Controlvs Control), no option for within-subjects 
  * Files must be highlighted in all columns  

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/source_17.png">
</p>
<p align="center">
  <em> Figure 17. ANOVA</em>
</p>

* Correlation (Pearson) 
  * Many options:  
    * You can conduct a correlation with a vector/column of values  
      * Age 
      * Neuropsychological assessments scores 
    * With or without a covariate  
      * Controlling for a value per person - correlating oscillatory activity with neuropsych scores, controlling for age 
    * Whole brain covariate  
      * This is a special case, used for DICS maps to control for amplitude per voxel 
  * The correlation will only run on highlighted files in G1 column 
* Fisher’s Z 
  * This function compares groups of correlation maps 
    * You will load your first correlation map into the “G1 Name” column, and you will load your second correlation map into the “G2 Name” column (just by loading both into the G1 Name column and moving one correlation map into the G2 column) 
    * This runs on a single correlation map per column (G1 and G2 only), so both must be highlighted 
    * You will need to know how many participants are in each group in order to calculate this)  
  * Saves a single map (NII) of Fisher’s Z values per voxel. 
