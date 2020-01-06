# Demo 3: Export Parameters, Calculating Metrics

This wiki page demonstrates five workflow options to train an NR metric:

* **Option 1:** export data to simple MATLAB variables (matrices)
* **Option 2:** export data to a spreadsheet
* **Option 3:** multiple linear or logistic regression using [calculate_metric.m](CalculateMetric) 
* **Option 4:** understand dataset differences using [compromise_NRpars.m](CompromiseNRpars)
* **Option 5:** implement a specific metric, as per [metric_sawatch.m](MetricSawatch) 

## Preliminaries

This demo assumes that you have already gone through [Demo #1](Demo1UnsharpForProgrammers) and calculated several parameters that you'd like to use to generate a metric. In general, it is easier to have all parameters loaded into the workspace before starting. See [Demo #1](Demo1) for **definitions**.

The NR parameters for this demo are available in `demo2.zip`, which should be unzipped into directory `C:\nr_data\`. The NR features are not provided, for space considerations. 

## Option 1. Export Data to Spreadsheet

Let us begin by calculating two parameters for the CCRIQ dataset. We will use **nrff_panIPS** and **nrff_unsharp**, which calculate features based on camera pan speed and the unsharp filter respectively. 

```matlab
>> load new_nr_datasets.mat;
>> base_dir = 'C:\nr_data\';
>> [NR_pars_panIPS] = calculate_features(ccriq_dataset, base_dir, 'none', @nrff_panIPS);
>> [NR_pars_unsharp] = calculate_features(ccriq_dataset, base_dir, 'none', @nrff_unsharp);
```

Alternatively, unzip the contents of `demo1.zip` and `demo2.zip` into directory `C:\nr_data\`. 
The important thing is to have parameters calculated that strictly adhere to the format specified in [calculate_features.m](CalculateFeatures). If the parameters have already been calculated, `calculate_features.m` will load the data and return quickly. 

Function [paramtomatrix](ParamToMatrix) exports parameter data into an Excel or CSV file. This is the recommended method for building metrics in MATLAB. 

This call exports the parameter data and MOS scores into an excel file named "example.xls".
```matlab
>> paramtomatrix(ccriq_dataset, [NR_pars_panIPS, NR_pars_unsharp], [], "excel", "example.xls");
```

Alternatively, this call exports the parameter data and MOS scores into a CSV file "example.csv"
```matlab
>> paramtomatrix(ccriq_dataset, [NR_pars_panIPS, NR_pars_unsharp], [], "csv", "example.csv");
```

You can then use any language of choice to manipulate the data and preform model creation. Popular alternatives are **R**, **Python**, **Stata**, **MS-Excel**, etc. 

## Option 2. Export Data to MATLAB

Function `paramtomatrix` also returns MATLAB variables with the same information as the Excel and CSV files created above. These variables provide a simplified interface to the information in `NR_pars_panIPS` and `NR_pars_unsharp`. This code also handles the issue of separating training data from verification data.  
```matlab
>> [Xtrain, Xtest, ytrain, ytest] = paramToMatrix(ccriq_dataset, [NR_pars_panIPS, NR_pars_unsharp], [], "none", "none");
```
where:
* `Xtrain` contains parameter data for all training media
* `ytrain` contains subjective data for all training media
* `Xtest` contains parameter data for all verification media
* `ytest` contains subjective data for all verification media
Note that these variables lack parameter name labels. Consult the CSV or Excel file for that information (see above).

## Option 3. Multiple Linear or Logistic Regression Using Calculate Metric

Functions [calculate_metric.m](CalculateMetric) and [load_pending_metric_struct](LoadPendingMetricStruct) work together to provide support for metric building. `load_pending_metric_struct` performs input validation on various components required to build a metric. `calculate_metric` takes the output of `load_pending_metric_struct` and calculates a metric
These functions provided an easy way to pass NR parameters into the various metric building functions provided by MATLAB. 

```matlab
>> [NR_pars_unsharp] = calculate_features(ccriq_dataset, base_dir, 'none', @nrff_unsharp);
>> [NR_pars_ae] = calculate_features(ccriq_dataset, base_dir, 'none', @nrff_auto_enhancement);
>> pending_calc_struct = load_pending_metric_struct(ccriq_dataset, [NR_pars_unsharp, NR_pars_ae], 'mlr', ["unsharp", "white level"]);
>> metric_struct = calculate_metric(pending_calc_struct);
```

Note that the input argument `["unsharp", "white level"]` is the list of NR parameters, identified by name. To easily discover what NR parameters are available, use function `analyze_NRpars.m`.
```
>> analyze_NRpars(ccriq_dataset, base_dir, @nrff_unsharp)
>> analyze_NRpars(ccriq_dataset, base_dir, @nrff_auto_enhancement)
```

## Option 4. Evaluate Dataset Differences for Optimal Compromises

Function [compromise_NRpars.m](CompromiseNRpars) provides insights into interactions between [subjective datasets](SubjectiveDatasets), NR parameter weights, and the overall performance of an NR metric built from those NR parameters. 
Let us build linear metrics using two parameters:
* nrff_unsharp.m NR parameter 1, "unsharp"
* nrff_panIPS.m NR parameter 7, "PanSpeed"

[compromise_NRpars.m](CompromiseNRpars) scales all MOSs and NR parameter values to [0..1] where 0 is best and 1 is worst.
The common scale helps us understand metric performance. 
Each linear metric coefficient is a fraction that indicates the importance of that NR parameter in the overall metric.

```matlab
>> compromise_NRpars([its4s_dataset its4s3_dataset its4s4_dataset konvid1k_dataset], base_dir, true, @nrff_unsharp, 1, true, @nrff_panIPS, 7, true)
```

NR parameters are specified in triples: pointer to NRFF function, the parameter number (see [analyze_NRpars.m](AnalyzeNRpars)), and a boolean indicating whether is positively correlated to MOS. 

This call to `compromise_NRpars.m` builds a two parameter linear model for four video quality datasets: ITS4S, ITS4S3, ITS4S4, and KonVID-1K. Dataset ITS4S4 focuses on a single impairment (pan speed) and was used to train the PanSpeed NR parameter 7 from `nrff_panIPS.m`. Consequently, the accuracy of PanSpeed is abnormally high for ITS4S4. 

Omitting preliminary status reports, the above code writes the following information to the MATLAB command line: 
```
Parameter List:
1  unsharp
2  PanSpeed

MOS scaled so 0 = best, 1 = worst

parameter scaling factors (before metric) are as follows:
1 - ((par 1) - 0.000 ) /  3.0000
1 - ((par 2) - 1.000 ) /  4.0000

Parameter to parameter correlations, pooled data
    1     2    
1   1.00  0.22 
2   0.22  1.00 

Parameter to dataset correlations
                       1     2    
               its4s   0.30  0.10 
              its4s3   0.48  0.35 
              its4s4   0.51  0.79 
            konvid1k   0.35  0.34 
              pooled   0.34  0.29>  

Linear metric weights and performance, when trained separately on each dataset
               its4s    0.56 * par1 +  0.06 * par2 +  0.14  ( 0.30 correlation)
              its4s3    0.69 * par1 +  0.39 * par2 +  0.04  ( 0.55 correlation)
              its4s4    0.47 * par1 +  0.81 * par2 + -0.14  ( 0.81 correlation)
            konvid1k    0.38 * par1 +  0.29 * par2 +  0.27  ( 0.45 correlation)
              pooled    0.47 * par1 +  0.28 * par2 +  0.18  ( 0.41 correlation)

See figure 1 for weighted compromise
```

The figure (not shown) graphs metric performance (Pearson correlation) of different compromises between the two parameters. The weight of par1 decreases (100%, 90%, ..., 10%, 0%) while the weight of par2 increases (0%, 10%, ..., 90%, 100%).
Thus, the plot helps the user understand the relative importance of each parameter for each dataset. 

Function [compromise_NRpars.m](CompromiseNRpars) can also be called for three or more NR parameters. In this case, the above graph is omitted. The example call below shows the relative importance of the three NR parameters in version 1 of [metric Sawatch](MetricSawatch), for six image quality datasets and four video quality datasets.
The third input argument is `false` because the NR parameters 1, 2, and 3 in `metric_sawatch.m` have already been scaled to [0..1].

```matlab
>> load new_nr_datasets.mat;
>> image_datasets = [bid_dataset ccriq_dataset cid2013_dataset cv_dataset its4s2_dataset livewild_dataset ];
>> video_datasets = [its4s_dataset its4s3_dataset its4s4_dataset konvid1k_dataset];
>> consumer_datasets = [image_datasets video_dataset];
>> compromise_NRpars(consumer_datasets, base_dir, false, @metric_sawatch, 1, true, @metric_sawatch, 2, true, @metric_sawatch, 3, true)

% Note: status information is omitted from this wiki

Parameter List:
1  white level
2  sharpness
3  panIPS

MOS scaled so 0 = best, 1 = worst

parameters NOT scaled. Assume already on [0..1] scale

Parameter to parameter correlations, pooled data
    1     2     3    
1   1.00  0.30  0.05 
2   0.30  1.00  0.25 
3   0.05  0.25  1.00 


Parameter to dataset correlations
                       1     2     3    
                 bid   0.16  0.47  0.00 
               ccriq   0.33  0.66  0.00 
             cid2013   0.48  0.75  0.00 
                 C&V   0.32  0.49 -0.00 
              its4s2   0.20  0.60  0.00 
           LIVE-Wild   0.18  0.50  0.06 
               its4s   0.00  0.31  0.10 
              its4s3   0.31  0.50  0.35 
              its4s4  -0.02  0.51  0.79 
            konvid1k   0.34  0.28  0.34 
              pooled   0.26  0.43  0.11 


Linear metric weights and performance, when trained separately on each dataset
                 bid    0.35 * par1 +  1.05 * par2 +  0.00 * par3 + -0.21  ( 0.49 correlation)
               ccriq    0.17 * par1 +  1.21 * par2 +  0.00 * par3 + -0.13  ( 0.67 correlation)
             cid2013    0.15 * par1 +  1.44 * par2 +  0.00 * par3 + -0.17  ( 0.75 correlation)
                 C&V    0.16 * par1 +  0.89 * par2 +  0.00 * par3 +  0.07  ( 0.50 correlation)
              its4s2    0.14 * par1 +  0.97 * par2 +  0.00 * par3 + -0.07  ( 0.60 correlation)
           LIVE-Wild    0.26 * par1 +  0.99 * par2 +  3.38 * par3 + -0.32  ( 0.51 correlation)
               its4s   -0.11 * par1 +  0.57 * par2 +  0.06 * par3 +  0.05  ( 0.31 correlation)
              its4s3    0.12 * par1 +  0.67 * par2 +  0.36 * par3 + -0.05  ( 0.57 correlation)
              its4s4   -0.13 * par1 +  0.44 * par2 +  0.77 * par3 + -0.18  ( 0.81 correlation)
            konvid1k    0.29 * par1 +  0.17 * par2 +  0.30 * par3 +  0.30  ( 0.49 correlation)
              pooled    0.24 * par1 +  0.68 * par2 +  0.01 * par3 +  0.07  ( 0.46 correlation)

Skipping weighted compromise; this analysis requires exactly two parameters
```

Compare this performance to the weights chosen for version 1 of metric Sawatch, which is stored in parameter 4.
Three important trends may be observed. 
First, `compromise_NRpars.m` (above) has slightly higher correlations for each dataset, because weights are allowed to change; while `analyze_NRpars.m` (below) has slightly lower correlations for each dataset, using fixed linear weights. 
Second, the "pooled" statistic reported last by `analyze_NRpars.m` plummets. 
The image datasets and video datasets use the [1..5] MOS scale differently, and so the strategy of "pooling without scaling" fails spectacularly. 
Third, metric Sawatch has unusually low accuracy for dataset ITS4S, because this dataset focuses on compression artifacts that are not explained by version 1 of metric Sawatch.

```matlab
>> analyze_NRpars([image_datasets video_datasets], base_dir, @metric_sawatch, 'par', 4);

4) sawatch 
bid              corr =  0.48  rmse =  0.89  percentiles [ 2.14, 2.78, 2.94, 3.06, 3.43]
ccriq            corr =  0.64  rmse =  0.79  percentiles [ 1.45, 2.81, 3.02, 3.22, 3.55]
cid2013          corr =  0.71  rmse =  0.63  percentiles [ 1.59, 2.99, 3.13, 3.26, 3.57]
C&V              corr =  0.48  rmse =  0.63  percentiles [ 1.63, 3.02, 3.14, 3.20, 3.38]
its4s2           corr =  0.58  rmse =  0.61  percentiles [ 1.61, 2.92, 3.08, 3.20, 3.53]
LIVE-Wild        corr =  0.50  rmse =  0.71  percentiles [ 1.89, 3.01, 3.14, 3.24, 3.55]
its4s            corr =  0.22  rmse =  0.75  percentiles [ 0.92, 2.49, 2.77, 2.98, 3.53]
its4s3           corr =  0.54  rmse =  0.64  percentiles [ 0.09, 2.16, 2.50, 2.83, 3.31]
its4s4           corr =  0.80  rmse =  0.52  percentiles [ 0.44, 1.49, 1.99, 2.44, 3.41]
konvid1k         corr =  0.46  rmse =  0.57  percentiles [ 0.10, 2.29, 2.73, 2.99, 3.54]

average          corr =  0.54  rmse =  0.67
pooled           corr =  0.08  rmse =  0.83  percentiles [ 0.09, 2.70, 2.97, 3.15, 3.69]
```

## Option 5: Implement a NR Metric

This repository offers a research platform. We assume that, once a metric is developed, it will be coded in a different language for distribution to users. However, there is also a need to feed the NR metric into future research. 
The NRFF format is not optimal for this purpose, because the NR features and NR parameters must be re-calculated.

This workflow offers an alternative: a function that computes a specific, known NR metric from NR parameters.
Our goal is a function that is compatible ompatible with the no reference feature function (NRFF) specifications used by [calculate_features.m](CalculateFeatures), [analyze_NRpars.m](AnalyzeNRpars), [compromise_NRpars.m](CompromiseNRpars) and [calculate_metric.m](CalculateMetric).

Of the many NRFF function call options, a metric function only needs two:
* 'group'
* 'parameter_names'

Plus a new interface option:
* 'compose'

To demonstrate, we will use the CCRIQ dataset described by `ccriq_dataset` and version 1 of [metric_sawatch.m](MetricSawatch). Begin by loading the dataset structures and initializing variables:
```matlab
>> load new_nr_datasets.mat;
>> image_datasets = [bid_dataset ccriq_dataset cid2013_dataset cv_dataset its4s2_dataset livewild_dataset ];
>> video_datasets = [its4s_dataset its4s3_dataset its4s4_dataset konvid1k_dataset];
>> consumer_datasets = [image_datasets video_dataset];
```

The 'group' option returns a short string that uniquely identifies this group of NR parameters and NR metric.
```matlab
>> metric_sawatch('group', consumer_datasets, base_dir)
ans =
    'sawatch'
```
The `parameter_names` option returns a cell array with each NR parameter and the NR metric. The three NR parameters are scaled to [0..1] and copied into Sawatch's data file. Thus, their values are available to provide RCA. 
```matlab
>> metric_sawatch('parameter_names', consumer_datasets, base_dir)
ans =
  1×4 cell array
    {'white level'}    {'sharpness'}    {'panIPS'}    {'sawatch'}
```

The 'compose' option calculates the NR metric from already calculated NR parameters. This code assumes that each NR parameter was calculated from an NRFF. For version 1 of Sawatch, the three NR parameters are calculated by `nrff_auto_enhancement.m`, `nrff_unsharp.m`, and `nrff_panIPS.m`.
```matlab
>> base_dir = 'C:\nr_data\';
>> metric_sawatch('compose', ccriq_dataset, base_dir);
```

The [metric_sawatch.m](MetricSawatch) code uses [calculate_features.m](CalculateFeatures) to load the features for each dataset in turn.  
The NR parameter and NR metric data are saved by dataset to "C:\nr_data\group_sawatch\" as explained in [Demo #1](Demo1). 