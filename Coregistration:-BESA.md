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

<figure align="center">
  <img src="https://github.com/js545/test_wiki/blob/main/images/coreg_1.JPG">
  <figcaption align = "center"> <b>Fig.1 - 4K Mountains Wallpaper</b></figcaption>
</figure>

| ![coreg_1.JPG](https://github.com/js545/test_wiki/blob/main/images/coreg_1.JPG) ||:--:|| <b>Image Credits - Fig.2 - 4K Mountains Wallpaper</b>|








