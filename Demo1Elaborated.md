# Demo #1 Elaborated: Download Datasets, Calculate NR Parameters, and Analyze Performance 

This wiki page demonstrates the workflow to run and analyze another developer's NR parameters. 

## Purpose

This demo is intended for programmers who want to understand implementation details. [Demo #1](Demo1) covers the same material in less detail, for people who only care about the interface and using the functions.

## Definitions
* **Mean Opinion Scores (MOS)** estimate overall quality; the usual range is [1..5] where 1 is bad and 5 is excellent.
* **Root cause analysis (RCA)** provides a systematic analysis of impairments. Why is the quality bad? How could the media be improved?
* **NR features** are frame or region level statistics that hold intermediate calculations (e.g., local estimate of blurring).
* **NR parameters** are media level statistics that provide RCA for one impairment (e.g., how blurry is this video?)
* **NR metrics** predict overall quality, usually MOS.
* **No Reference Feature Functions (NRFF)** calculate a **group** of related NR features and NR parameters.

See the 2020 HVEI paper ["Open Software Framework for Collaborative Development of No Reference Image and Video Quality Metrics"](Publications) to learn why RCA is critical and how to develop NR features and NR parameters.

## Step 1. Organize Training Data

Download the [subjective dataset](SubjectiveDatasets) CCRIQ. This dataset's rigorous test design will provide insights when we analyze our NR parameter.

Load `new_nr_datasets.mat` to access the [dataset structure](DatasetStructure) that describes the CCRIQ dataset: `ccriq_dataset`. Update the path to match the CCRIQ media directory. Note the CCRIQ dataset is only one among several datasets that are included in new_nr_datasets.mat.  

```matlab
>> load new_nr_datasets.mat;
>> ccriq_dataset.path = 'C:\nr_datasets\ccriq\';
>> save new_nr_datasets.mat *_dataset;
```

## Step 2. Calculate NR Features and NR Parameters

For this demo, we will use the no-reference feature function (NRFF) `nrff_unsharp.m`. 
Each NRFF describes a group of NR features and a group NR parameters. The theme for `nrff_unsharp.m` is using the unsharp filter to detect blurring. This is a spatial information (SI) impairment, so the NR features are calculated on each image or video frame separately.   

Either run these NRFF on the CCRIQ dataset or download the data from repository file `demo1.zip` into directory `C:\nr_data\`. These NRFF may be calculated using the following MATLAB commands.  

```matlab
>> base_dir = 'C:\nr_data\';
>> calculate_NRpars(ccriq_datasets, base_dir, 'stimuli', @nrff_unsharp);
```
Function `calculate_NRpars.m` provides the control and looping structure to run `nrff_unsharp.m` on multiple media and multiple datasets.
For example, you can replace `ccriq_dataset` with `[ccriq_dataset its4s2_dataset]` to calculate `nrff_unsharp.m` on both the CCRIQ and ITS4S2 datasets.
If you must kill MATLAB or turn off the computer unexpectedly, execute the above command again, and `calculate_NRpars.m` will pick up where it left off.
The 'stimuli' option enables parallel processing at the media level. Each thread will calculate all NR features and NR parameters for a single image or video. 

Function `calculate_NRpars.m` creates sub-directory 'group_unsharp' underneath the base directory with the following contents:

* .\group_unsharp\NRpars_unsharp_ccriq.mat
* .\group_unsharp\features\Y_range\ 
* .\group_unsharp\features\Y_unsharp_above95%\

`nrff_unsharp.m` calculates two NR features, _Y_range_ and _Y_unsharp_above95%_, and saves them to `[base_dir 'group_unsharp\features']` in subdirectories with the NR feature's name. The feature data for each media is saved to a *.mat file named for the media.

Most people will never need to load and examine NR features. Function `calculate_NRpars.m` does this for you.
If you want to examine the NR feature variable format, execute
```matlab
>> load([base_dir 'group_unsharp\features\Y_range\ccriq_AutumnMountains_A-4k_phon_1mp.mat'])
```
to obtain variable `data` with size (1,1,1,99). The first dimension is always one (1). The second dimension, time, is one unit long because CCRIQ contains images. The 3rd and 4th dimension hold the NR feature data, here a (1,99) vector. _Y_range_ splits each image into roughly 100 regions, using function [divide_100_blocks.m](Divide100Blocks).

**ccriq_AutumnMountains_A-4k_phon_1mp** is the name `ccriq_dataset` uses for media file **AutumnMountains_A_phon_1mp.jpg**. The media name includes two pieces of information missing from the file name: the test name (CCRIQ) and whether the image was displayed on a 4K or HD monitor. See the [dataset structure](DatasetStructure) wiki page a discussion of media names.

File **NRpars_unsharp_ccriq.mat** contains the NR parameters calculated by `nrff_unsharp.m` for dataset CCRIQ. When `nrff_unsharp.m` is calculated on more datasets, other NR parameter files will be added to this directory (e.g., 'NRpars_unsharp_bid.mat' for the BID dataset).

Most people will never use the NR parameter format directly. 
They will either export the NR parameter data or use functions supplied by this repository. See the [Demo #3](Demo3) for details.
If you want to examine the NR parameter variable format, execute
```matlab
>> load([base_dir 'group_unsharp\NRpars_unsharp_ccriq.mat'])
```
to obtain variable `NRpars`. This structure contains the parameter names, media names, parameter values, the dataset name, and a status variable to help `calculate_NRpars.m` keep track of progress.
All other information is left in the [dataset structure](DatasetStructure) variable. 

## Step 3. Analyze NR Parameters

Function [analyze_NRpars.m](AnalyzeNRpars) analyzes the performance of the NR parameters calculated by one NRFF. Function `nrff_unsharp.m` calculates one NR parameter, _unsharp_. To analyze _unsharp_, execute:
```matlab
>> analyze_NRpars(ccriq_dataset, base_dir, @nrff_unsharp, 'plot');
```
The following information will appear on the MATLAB command line. For brevity, we omitted the function's introductory information.
```matlab
1) unsharp 
ccriq            corr =  0.61  rmse =  0.81  percentiles [ 0.55, 1.50, 1.84, 2.17, 3.16]

average          corr =  0.61  rmse =  0.81
```
Function [analyze_NRpars.m](AnalyzeNRpars) calculates Pearson correlation, root mean square error (RMSE), NR parameter value percentiles (0%, 25%, 50%, 75%, and 100%), and a scatter plot (not shown). 

Note that [analyze_NRpars.m](AnalyzeNRpars) only uses the **training data** for this analysis. 10% of CCRIQ's images are set aside as **verification data**. See the [dataset structure](DatasetStructure) discussion of training and verification for more information.

We will now compare the performance of _unsharp_ for the CCRIQ dataset's main design variable: monitor resolution. 
4K monitors have approximately twice the resolution horizontally and vertically of full HD (FHD) monitor (1080 x 1920 pixels). However, the perceptual quality impact is modest, as shown in the [CCRIQ publication](https://www.its.bldrdoc.gov/publications/details.aspx?pub=2820). Thus, it is important to check whether an NR parameter over-penalizes or under-penalizes the quality of images displayed on 4K monitors.   

First, we will find out what [categories](DatasetStructure) available for the CCRIQ dataset using the *'info'* flag to **analyze_NRPars**.
```matlab
>> analyze_NRpars(ccriq_dataset, base_dir, @nrff_unsharp, 'info');

Available categories for analysis:
Dataset ccriq
- Category 4 - 4K FHD 
- Category 5 - PhoneTablet Compact DSLR 
- Category 6 - FullSun Indoor Dim Night 
- Category 7 - A B D E F G H I J K L M N O P Q R S T U V W X 
- Category 8 - AutumnMountains BeachToys BouquetDimClose BuildingNightFlashDisabled DenverBotanicGardensGreenhouse EvacuationPlan FlowerSpotFlashDisabled FLowerSpotFlashDisabled GolfCourse Lady&Fence Lady&FenceFlashDisabled Lady&Metal Lady&MetalFlashDisabled MachenIllustrationsFoxStBridge MarthaDanielPainting MirrorBallConfetti ParkingNight1 Sushirolls WinterPeaks 
```
For each category, `analyze_NRpars.m` lists available options, implemented as MATLAB categorical data. Categories with identical categorical data are omitted.

We want category four, monitor resolution.
The below MATLAB command analyzes _unsharp_ for the CCRIQ dataset, split by monitor resolution, and creates three plots: overall, FHD monitor, and 4K monitor. 
These plots and statistics indicate whether the NR parameter has any particular biases toward 4K monitor displays. The `nrff_unsharp.m` code does this (see the `'pars'` mode), but we can see from the below analysis that there is room for improvement. 

```matlab
>> analyze_NRpars(ccriq_dataset, base_dir, @nrff_unsharp, 'plot', 'category', 4);

Loading NR parameters. This will be very slow, if not yet calculated
unsharp already calculated for ccriq

NR parameters loaded

*************************************************************
NRFF Group unsharp

--------------------------------------------------------------
1) unsharp 
ccriq            corr =  0.61  rmse =  0.81  percentiles [ 0.55, 1.50, 1.84, 2.17, 3.16]

average          corr =  0.61  rmse =  0.81


Analyze by Monitor resolution

FHD              corr =  0.56  rmse =  0.81  percentiles [ 0.55, 1.44, 1.69, 2.00, 2.43]
4K               corr =  0.69  rmse =  0.77  percentiles [ 0.61, 1.64, 1.98, 2.44, 3.16]
```

When `nrff_unsharp.m` has been calculated for multiple datasets, `analyze_NRpars.m` creates a table that allows comparisons. The full report is provided. NR features from these other datasets are not provided in `demo1.zip` due to size considerations. 

```matlab
>> analyze_NRpars([bid_dataset ccriq_dataset cid2013_dataset cv_dataset its4s2_dataset livewild_dataset], base_dir, @nrff_unsharp, 'plot');

Loading NR parameters. This will be very slow, if not yet calculated
unsharp already calculated for bid

unsharp already calculated for ccriq

unsharp already calculated for cid2013

unsharp already calculated for C&V

unsharp already calculated for its4s2

unsharp already calculated for LIVE-Wild

NR parameters loaded

*************************************************************
NRFF Group unsharp

--------------------------------------------------------------
1) unsharp 
bid              corr =  0.50  rmse =  0.88  percentiles [ 0.66, 1.37, 1.65, 1.86, 2.55]
ccriq            corr =  0.61  rmse =  0.81  percentiles [ 0.55, 1.50, 1.84, 2.17, 3.16]
cid2013          corr =  0.73  rmse =  0.61  percentiles [ 0.00, 1.66, 1.93, 2.19, 2.88]
C&V              corr =  0.50  rmse =  0.62  percentiles [ 0.77, 1.75, 1.93, 2.07, 2.37]
its4s2           corr =  0.55  rmse =  0.62  percentiles [ 0.68, 1.60, 1.86, 2.05, 2.68]
LIVE-Wild        corr =  0.49  rmse =  0.71  percentiles [ 0.74, 1.82, 2.02, 2.18, 2.71]

average          corr =  0.56  rmse =  0.71
pooled           corr =  0.50  rmse =  0.76  percentiles [ 0.00, 1.62, 1.89, 2.11, 3.16]
```
Statistics after the label **average** report the average  Pearson Correlation and the average RMSE across all datasets.
Mathematically, averaging Pearson correlation values is questionable, but the information is valuable nonetheless.

Statistics after the label **pooled** are computed on all datasets media pooled together. 
This data is even more questionable and these statistics must be used with caution. Errors of unknown magnitude impact pooled dataset MOSs. As this repository is first released, individual dataset MOSs are pooled without rescaling to compensate for differences between experiments.
Objective methods to correct this problem, like the [Iterated Nested Least Squares Algorithm (INLSA)](https://www.its.bldrdoc.gov/resources/video-quality-research/inlsa.aspx), will require more accurate NR parameters and NR metrics than currently exist.

Note that each dataset's MOSs are linearly scaled to [1..5] to simplify the statistics, plots, and pooling demonstrated above. 

## Step 4. Modify and Repeat

NR parameter analysis will reveal problems with the NR features and NR parameters. For example, [analyze_NRpars.m](AnalyzeNRPars) provides options to apply a square or square root before analysis, to remove non-linearities. If this provides satisfactory results, the square or square root function would be added to the NR parameter calculation. For an example, see the `nrff_unsharp.m` code, mode `'pars'`.

To re-calculate NR parameters without re-calculating NR features, delete the NR parameter files. In the example above, go to the base directory ('C:\nr_data\') and delete file 'group_unsharp\NRpars_unsharp_ccriq.mat'. As long as the NR feature data for each media is significantly smaller than the media files, [calculate_NRpars.m](CalculateNRpars) will run quickly. As an exercise, erase the NR parameter file and run the `calculate_NRpars` command in Step 2.