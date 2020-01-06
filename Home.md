Welcome to the NRMetricFramework wiki!

NRmetric is an open software framework for collaborative development of No Reference (NR) metrics for Image Quality Analysis (IQA) and Video Quality Analysis (VQA). This framework includes the support tools necessary to begin research and avoid common mistakes. The vision is a series of NR-VQA metrics that build upon each other to industry requirements for scope, accuracy, and capability.

This wiki provides function documentation for the NRmetric GitHub repository. 

## Overview

**No-reference (NR) metrics** are algorithms that predict the quality of an image or video, using only the pixel values. 

The intention of repository is to take a more inclusive philosophy and also support metrics that analyze some information from **compressed bit-streams**. However, the necessary support functions are not yet implemented.

This repository does not contain image quality analysis (IQA) and video quality analysis (VQA) datasets. See the [subjective datasets](SubjectiveDatasets) wiki page for information on where to download suitable datasets.

## Example Workflow

The main functions that the general end-user will be concerned with are **import_dataset.m**, **export_dataset.m**, **calculate_features**, and **calculate_metric**.

As an example of a general front-to-back workflow, starting from raw-data to metric, would look something like this:
```
% load variables that describe datasets (e.g., ccriq_dataset)
>> load new_nr_dataset.mat
>> base_dir = 'C:\nr_data\';
% calculate features
>> [NR_pars] = calculate_features(ccriq_dataset, base_dir, 'none', @nrff_unsharp);
% analyze the data
>> analyze_NRpars(ccriq_dataset, base_dir, @nrff_unsharp);
% fit a metric to the subjective data
>> pending_calc_struct = load_pending_metric_struct(data_set, NR_pars, 'mlr', true, ["PrimaryMean"]);
>> metric_struct = calculate_metric(pending_calc_struct, true);
```

For a more detailed tutorial, see [Demo #1](Demo1), [Demo #2](Demo2), and [Demo](Demo3).

## Tutorials / Demos 
- [Demo #1](Demo1) â€” get started
- [Demo #1 Elaborated](Demo1Elaborated) â€” with extra information for programmers
- [Demo #2](Demo2) â€” code NR parameters
- [Demo #3](Demo3) â€” train NR metrics

## References
- [Dataset Structure](DatasetStructure)
- [License](License)
- [NR Metrics and RCA](NRMetrics) currently availalbe
- [Publications](Publications)
- [Subjective Datasets](SubjectiveDatasets)
- [Wishlist](Wishlist)

## Main Functions
- [import_dataset.m](ImportDataset#user-content-matlab-function-import_datasetm)
- [calculate_features.m](CalculateFeatures#user-content-matlab-function-calculate_features)
- [load_pending_metric_struct.m](LoadPendingMetricStruct)
- [calculate_metric.m](CalculateMetric#user-content-matlab-function-calculate_metricm)

## Functions for Analysis
- [analyze_NRpars.m](AnalyzeNRpars#user-content-matlab-function-analyze_nrparsm)
- [compromise_NRpars.m](CompromiseNRpars#user-content-matlab-function-compromise_nrpars)

## Exporting Functions
- [export_dataset.m](ExportDataset#user-content-matlab-function-export_datasetm)
- [paramToMatrix.m](ParamToMatrix#user-content-matlab-function-paramtomatrixm)

## Media Read, Write, and Color Space Conversion
- [convert_media.m](ConvertMedia)
- [read_avi.m](ReadAvi)
- [read_media.m](ReadMedia)
- [rgb2ycbcr_double.m](rgb2ycbcr_double)
- write_avi.m â€” write a video to an uncompressed AVI file

## Image Processing Functions
- display_color_xyt.m â€” display YCbCr (or YUV) image, pixel-for-pixel
- display_xyt.m â€” display luma (Y) image, pixel-for-pixel
- [divide_100_blocks.m](Divide100Blocks)
- filter_sobel.m â€” Sobel filter
- filter_si_hv_adapt.m â€” large edge [spatial information (SI) filter](https://www.its.bldrdoc.gov/resources/video-quality-research/guides-and-tutorials/spatial-information-si-filter.aspx)
- filter_smooth.m â€” bandpass filter with characteristics similar to SI filter used by filter_si_hv_adapt.m
- image_scale.m â€” scale image to monitor used during subjective test
- [st_statistic.m](STstatistic)
- [valid_region_search_nosafety.m](ValidRegionSearchNoSafety)

## Acknowledgements

The first version of the code in this repository was designed and made available by:
* The Institute for Telecommunication Sciences (ITS), which is the research & engineering branch of the National Telecommunication and Information Administration (NTIA), a part of the U.S. Department of Commerce (DOC)
* The Public Safety Communication Research (PSCR) Division of the National Institute for Standards and Technology (NIST), a part of the U.S. Department of Commerce (DOC)

This repository was made possible in part by discussions and work conducted in the Video Quality Experts Group ([VQEG](https://www.its.bldrdoc.gov/vqeg/vqeg-home.aspx)), especially the efforts of the No Reference Metrics (NORM) project and the Video and Image Models for consumer content Evaluation (VIME) project. 

## License

[License](License)