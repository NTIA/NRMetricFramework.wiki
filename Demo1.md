# Demo #1: Download Datasets, Calculate NR Parameters, and Analyze Performance 

This wiki page demonstrates the workflow to run and analyze another developer's NR parameters.

## Purpose

This demo is intended for people who only care about the interface and using the functions. [Demo #1 Elaborated](Demo1Elaborated) covers the same material and code but provides more details about implementation and execution.

### Definitions
* **Mean Opinion Scores (MOS)** estimate overall quality; the usual range is [1..5] where 1 is bad and 5 is excellent.
* **Root cause analysis (RCA)** provides a systematic analysis of impairments. Why is the quality bad? How could the media be improved?
* **NR features** are frame or region level statistics that hold intermediate calculations (e.g., local estimate of blurring).
* **NR parameters** are media level statistics that provide RCA for one impairment (e.g., how blurry is this video?)
* **NR metrics** predict overall quality, usually MOS.
* **No Reference Feature Functions (NRFF)** calculate a **group** of related NR features and NR parameters.

See the 2020 HVEI paper ["Open Software Framework for Collaborative Development of No Reference Image and Video Quality Metrics"](Publications) to learn why RCA is critical and how to develop NR features and NR parameters.

## Step 1. Organize Training Data

Download and load the [subjective dataset](SubjectiveDatasets) CCRIQ into MATLAB. 

In the code below, the user should update the path to match the directory the CCRIQ Dataset is downloaded into.

```matlab
>> load new_nr_datasets.mat;
>> ccriq_dataset.path = 'C:\nr_datasets\ccriq\';
>> save new_nr_datasets.mat *_dataset;
```

## Step 2. Calculate NR Features and NR Parameters

For this demo, we will use the no-reference feature function (NRFF) `nrff_unsharp.m` which describes blurring in images.

The below code runs the NRFF on the CCRIQ dataset to calculate features. Either run these NRFF on the CCRIQ dataset or download the data from repository file `demo1.zip` into directory `C:\nr_data\`. 

```matlab
>> base_dir = 'C:\nr_data\';
>> calculate_NRpars(ccriq_dataset, base_dir, 'stimuli', @nrff_unsharp);
```
The function `calculate_NRpars.m` creates a sub-directory 'group_unsharp' underneath the base directory with the following contents:

* .\group_unsharp\NRpars_unsharp_ccriq.mat
* .\group_unsharp\features\Y_range\ 
* .\group_unsharp\features\Y_unsharp_above95%\

`nrff_unsharp.m` calculates two NR features:

* _Y_range_ 
* _Y_unsharp_above95%_, 

and saves them to `[base_dir 'group_unsharp\features']` in subdirectories with the NR feature's name. The feature data for each media is saved to a *.mat file named after the media.

File **NRpars_unsharp_ccriq.mat** contains the NR parameters calculated by `nrff_unsharp.m` for the dataset CCRIQ.

To examine the NR parameter variable format using the MATLAB variable window, execute
```matlab
>> load([base_dir 'group_unsharp\NRpars_unsharp_ccriq.mat'])
```
to obtain variable `NRpars`. This structure contains the parameter names, media names, parameter values, the dataset name, and other relevant information.

## Step 3. Analyze NR Parameters

Function [analyze_NRpars.m](AnalyzeNRpars) analyzes the performance of the NR parameters calculated by one NRFF. Function `nrff_unsharp.m` calculates one NR parameter, _unsharp_. To analyze _unsharp_, execute:

```matlab
>> analyze_NRpars(ccriq_dataset, base_dir, @nrff_unsharp, 'plot');

1) unsharp 
ccriq            corr =  0.61  rmse =  0.81  percentiles [ 0.55, 1.50, 1.84, 2.17, 3.16]

average          corr =  0.61  rmse =  0.81
```

The function [analyze_NRpars.m](AnalyzeNRpars) calculates:
* Pearson correlation,
* root mean square error (RMSE)
* NR parameter value percentiles (0%, 25%, 50%, 75%, and 100%),
* a scatter plot (not shown). 

Note that [analyze_NRpars.m](AnalyzeNRpars) only uses the **training data** for this analysis. 10% of CCRIQ's images are set aside as **verification data**. See the [dataset structure](DatasetStructure) discussion of training and verification for more information.

### Categorical Comparison

We will now compare the performance of _unsharp_ for the CCRIQ dataset's main design variable: monitor resolution. 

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
For each category, `analyze_NRpars.m` lists available options.

We want category four, monitor resolution.

The below MATLAB command analyzes _unsharp_ for the CCRIQ dataset, split by monitor resolution, and creates three plots: 

* overall
* FHD monitor
* 4K monitor 

These plots and statistics indicate whether the NR parameter has any particular biases toward 4K monitor displays. 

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

OBOBOBaverage          corr =  0.61  rmse =  0.81


Analyze by Monitor resolution

FHD              corr =  0.56  rmse =  0.81  percentiles [ 0.55, 1.44, 1.69, 2.00, 2.43]
4K               corr =  0.69  rmse =  0.77  percentiles [ 0.61, 1.64, 1.98, 2.44, 3.16]
```

When `nrff_unsharp.m` has been calculated for multiple datasets, `analyze_NRpars.m` creates a table that allows comparisons between datasets. The full report is provided. 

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

Note that each dataset's MOSs are linearly scaled to [1..5] to simplify the statistics, plots, and pooling demonstrated above. 

## Step 4. Modify and Repeat

NR parameter analysis will reveal problems with the NR features and NR parameters. For example, [analyze_NRpars.m](AnalyzeNRPars) provides options to apply a square or square root before analysis, to remove non-linearities. 

If this provides satisfactory results, the square or square root function can be added to the NR parameter calculation to update the parameters. For an example, see the `nrff_unsharp.m` code, mode `'pars'`.

To re-calculate NR parameters without re-calculating NR features, delete the NR parameter files.