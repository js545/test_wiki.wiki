MRI coregistration is the process of linking syncing the functional data with the structural data, by coregistering the common markers (i.e. fiducials and head surface points to the MRI surface). For the BESA suite/pipeline, this is done in BESA MRI. MRIs must first be segmented (hyperlink here) in BESA MRI to be used for coregistration.

## Considerations

* How many of your subjects have usable individual MRIs? Is it different by group/other variable you may be interested in (i.e., age, education, etc.)? 
* Are you able to locate demographically-matched to other MRIs for those who do not have usable MRIs if only missing a few (and not confounded by other variables)? 
  * Can match by age/sex and/or height/weight 
  * Only find individual matches if you’re only missing a few 
* If different by group or other variable of interest, or if there are many missing overall, it is best to use a template 
  * Choose an appropriate template for your age range/group of interest when possible, please ask for help with this process before proceeding 
* Coregistration This is one of the steps most susceptible to introducing error in your processing of the data, altering your ability to properly source model your data. Please follow these steps carefully and always feel free to ask for help or guidance, even just to double check that things look okay. A mistake at this stage of processing will result in you needing to redo all subsequent steps, or risk greater error in your final results. 

## Coregistration Steps

* Must extract/create the .sfh file from the parent .fif before you can coregister. In BESA Research, go to File > MRI Coregistration, and save the .sfh when prompted: 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_1.png">
</p>
<p align="center">
  <em> Figure 1. Selecting MRI Coregistration in BESA Research. Must begin the coregistration process in BESA Research, in order to get the necessary digitization data to match with MRI data. Coregistration window in BESA Research and making .sfh file for coregistration. Must make the .sfh file from the parent .fif. This extracts the digitized headpoints and markers so that we can match up these points to the MRI head surface.</em>
</p>

* If not automatically opened by BESA Research, open BESA MRI  

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_2.png">
</p>
<p align="center">
  <em> Figure 2. Opening BESA MRI. Can open directly from BESA Research or from stand-alone shortcut for BESA MRI. </em>
</p>

  * Click Accept at prompt for software license warning. 


<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_3.png">
</p>
<p align="center">
  <em> Figure 3. BESA MRI opening prompt. Click ok on license prompt</em>
</p>

  *  Note: If this is your first time opening or if you have recently moved projects in to the BESA MRI folder, you may have to go to File > Update Data Folder Info, then proceed. 


<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_4.png">
</p>
<p align="center">
  <em> Figure 4. BESA MRI update data folder info. Any time anything is added to the BESA MRI projects folder, you must manually update data folder info in order to find it within BESA MRI.</em>
</p>

*  BESA MRI will open to a Home screen with 4 main options, you will choose Start New Coregistration  

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_5.png">
</p>
<p align="center">
  <em> Figure 5. BESA MRI Start Project window. Initial start point within BESA MRI. To begin a new coregistration project, select Start New Coregistration.</em>
</p>

* Options in BESA MRI 3.0 (note menu on the far right: default is none checked, can proceed as is if you don’t need individual head models [BEM/FEM]—ask about these options before choosing them.) 
  * Default all unchecked, click next. 


<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_6.png">
</p>
<p align="center">
  <em> Figure 6. BESA MRI initial options. Lots of options available, default none checked. Please ask senior lab members before selecting these options.</em>
</p>

* Select Input Project (the MRI to be used for this subject): 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_7.png">
</p>
<p align="center">
  <em> Figure 7. BESA MRI select input project. Select input project to find the appropriate MRI for coregistration. Select the appropriate subject ID and subsequent previously segmented T1 for your file to coregister.</em>
</p>

* Mark your Fiducials: 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_8.png">
</p>
<p align="center">
  <em> Figure 8. BESA MRI: Nasion, Left Preauricular, Right Preauricular</em>
</p>

  * Nasion and Preauriculars: Here’s an example of the marks we place at digitization as a guide of where these landmarks should be. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_9.png">
</p>
<p align="center">
  <em> Figure 9. Fiducials at digitization.</em>
</p>

  * Note: Fiducial pictures are now taken for all subjects, you should consult these pictures to better match to the individual’s anatomy. Please ask for current directory of where these pictures reside for your study before beginning.  
* Now click Select Coregistration File 
  * Note: make sure you’re selecting the correct individual’s .sfh file. The default folder that opens is not always the correct participant’s folder 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_10.png">
</p>
<p align="center">
  <em> Figure 10. BESA MRI select coregistration file. Select the appropriate coregistration file (.sfh). Open .sfh file. Open the appropriate .sfh file for the subject to be coregistered.</em>
</p>

* Check the head surface point fit: 
  * First, check for points that are far off of the head surface (see point noted in the red box below). Such deviant points may occur from lifting the pen at digitization while still holding down the button, or nearby electronics or metal “pulling” drawing ppoints toward it. These points need to be removed in order to fit well. If there are points that need to be removed, use the coreg_headpoint_plot (hyperlink here) on the .sfh file, find and remove the point from the file and save, and then reload the updated file in BESA MRI by clicking the Select Coregistration File again and proceed. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_11.png">
</p>
<p align="center">
  <em> Figure 11. Outlier points to be removed.</em>
</p>

  * Next, click into the Advanced Settings nearest the top of the screen. Set Electrodes to 0 and MEG Coils to 0.8 and select OK. 
    * No electrodes were placed/digitized, so that’s why we set it to 0. MEG coils are slightly raised from the skin surface, thereby adding some amount of error, that’s why we weight them slightly less than 1.  

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_12.png">
</p>
<p align="center">
  <em> Figure 12. BESA MRI advanced settings window. Setting electrodes to 0 (none present at digitization), and MEG coils to 0.8 (slightly less weighted since just off the skin surface).</em>
</p>

* Check the fit visually by rotating the head surface and checking for points beneath the skin surface or off the head. You can also check/uncheck the head surface to look at the distribution of points. Also note the Mean Distance Error.  This is the average distance of the points from the surface of the head (surface points and HPI coils) or from whereour we marked (fiducials) following the auto-fit. We are trying to minimize this number. We generally consider a  good fit to be under 2.5 mm (especially if you are using the individual’s MRI), but anything under 3mm is acceptable. It is  important to make sure the fiducials are in a place that makes physiologic sense (see the example fiducial markers picture above) and that the head surface points and cHPI coils are in acceptable places when visually inspecting. You should try to minimize this error, within reason.  
  * Ways to minimize mean distance error: 
    * Adjusting fiducial points: Go back to mark fiducials step and adjust placement within reason. You should always check the individual’s fiducial pictures for guidance, and/or ask for help. Note that the skin surface you see is extracted from the structural MRI data and is an estimate.  It is accurate, within reason.  Note that some MRIs are blurry and this is due to head motion in the scanner. In these cases, the skin surface will be less accurate. Do not place the fiducial markings far outside of where they are intended to be simply to minimize the mean distance error. This will lead to significant alterations in source imaging accuracy. 
    * Checking for outlier points: If there are many points ”floating” above the surface of the head—particularly if there are many points concentrated in a particular region that are different distances from the surface—you may need to remove points to ensure best fit. Be careful, you don’t want to remove too many points (at least retain 100 or more) or fits may be invalidwill be poor. Feel free to ask for help if you think you may need to remove points to optimize fit. 
    * Similarly, if there are a number of points “buried” in the head (you can check this by toggling the head on and off in the display menu) then you may need to adjust your fiducial locations and/or delete head points to improve the model. Feel free to ask for help in adjusting your fiducials or head points to improve fit. 
    * Special case: if you are using a template, the template may not fit the participants head shape/size well. You can consider using a different template/matched brain, or you may have to exclude the participant if unable to obtain a good fit. Please ask for help if you are facing this issue.  
    * Note: It is possible, especially if you are not using the individual’s MRI, that there is simply not a good fit possible, which could be due to a variety of factors including poor digitization, poor MRI skin surface reconstruction, etc., in which you may have to exclude that participant from further analyses. Please ask for help if you are facing this issue.  You want to avoid excluding participants whenever possible, so please consult a senior MEG scientist before deciding to exclude. 

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_13.png">
</p>
<p align="center">
  <em> Figure 13. Examining fit. Always check your fit, both by examining the points on/off the head surface (can check/uncheck the surface to get a closer look) and by noting the mean distance error.</em>
</p>

  * Once you have obtained acceptable fit and recorded your Mean Distance Error in your preprocessing sheet, click Finish and save the project, appending the project name to the beginning of the name, replacing the portion of the auto generated name preceding the subject name—see picture for guidance). Return to BESA Research to continue preprocessing steps.  

<p align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_14.png">
</p>
<p align="center">
  <em> Figure 14. Saving your coregistration in BESA MRI.</em>
</p>

## Troubleshooting
* If your fiducials are hidden from view when first opening the file, it may be the case that the current subject’s head is slightly larger than the previous one, and the fiducials may be stuck under the skin surface. This occurs because BESA ‘remembers’ where the previous fiducials were placed for the last file completed. To fix this, try to find a head that is smaller, or go back to the previous file, then move each of the fiducial points to either the tip of the nose or top of the head, close that file, then reopen your file you were working on, move the fiducials down to their proper placement and proceed as usual. Please ask for help if you’re still having trouble, sometimes it takes a few tries. 





