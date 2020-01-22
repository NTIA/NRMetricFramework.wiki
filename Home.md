Welcome to the NRMetricFramework wiki!

NRMetricFramework is an open software framework for collaborative development of No Reference (NR) metrics for Image Quality Analysis (IQA) and Video Quality Analysis (VQA). This framework includes the support tools necessary to begin research and avoid common mistakes. The vision is a series of NR-VQA metrics that build upon each other to industry requirements for scope, accuracy, and capability.

This wiki provides function documentation for the NRMetricFramework GitHub repository. 

## Overview

**No-reference (NR) metrics** are algorithms that predict the quality of an image or video, using only the pixel values. This repository takes an inclusive philosophy. We want to also support metrics that analyze some information from **compressed bit-streams**, but the necessary support functions are not yet implemented.

This repository does not contain images and videos. See the [subjective datasets](SubjectiveDatasets) wiki page for information on where to download suitable datasets.

## Tutorials / Demos 
- [Demo #1](Demo1) — get started
- [Demo #2](Demo2) — code NR parameters
- [Demo #3](Demo3) — train NR metrics

## References
- [Dataset Structure](DatasetStructure) — variables that describe subjective datasets
- [License](License) — software disclaimer / release 
- [List of Metrics](ListMetrics) — list of NR metrics in this repository
- [Publications](Publications) — papers that describe this repository 
- [Subjective Datasets](SubjectiveDatasets) — list of subjective datasets for no reference metric research
- [Wishlist](Wishlist) — future capabilities

## Main Functions
- [analyze_NRpars.m](AnalyzeNRpars)
- [import_dataset.m](ImportDataset)
- [calculate_NRpars.m](CalculateNRpars)
- [compromise_NRpars.m](CompromiseNRpars)

## Exporting Functions
- [export_dataset.m](ExportDataset)
- [export_NRpars.m](export_NRpars)

## Media Functions 
- [convert_media.m](ConvertMedia) — convert videos to uncompressed AVI
- [display_xyt.m and display_color_xyt.m](DisplayImage) — shown an image or video
- [read_avi.m](ReadAvi) — read an uncompressed AVI file
- [read_media.m](ReadMedia) — read a dataset's media
- [rgb2ycbcr_double.m](rgb2ycbcr_double) — color space conversion: RGB to YCbCr

[comment]: <> (- write_avi.m — write a video to an uncompressed AVI file)

[comment]: <> (- ycbcr2rgb_double.m — color space conversion: YCbCr to RGB)

## Image Processing Functions
- [divide_100_blocks.m](Divide100Blocks) — specify 100 regions, roughly equal in size
- filter_sobel.m — Sobel filter
- filter_si_hv_adapt.m — large edge [spatial information (SI) filter](https://www.its.bldrdoc.gov/resources/video-quality-research/guides-and-tutorials/spatial-information-si-filter.aspx)
- filter_smooth.m — bandpass filter with characteristics similar to SI filter used by filter_si_hv_adapt.m

[comment]: <> (- image_scale.m — scale image to monitor used during subjective test)

- [st_statistic.m](STstatistic)
- [valid_region_search_nosafety.m](ValidRegionSearchNoSafety)

## Acknowledgements

If you use this repository in your research or product development, please reference this GitHub repository and the paper listed below:

> Margaret H. Pinson, Philip J. Corriveau, Mikołaj Leszczuk, and Michael Colligan, "Open Software Framework for Collaborative Development of No Reference Image and Video Quality Metrics," _Human Vision and Electronic Imaging (HVEI)_, Jan. 2020.

The first version of the code in this repository was designed and made available by:
* The Institute for Telecommunication Sciences (ITS), which is the research and engineering branch of the National Telecommunications and Information Administration (NTIA), an agency of the U.S. Department of Commerce (DOC)
* The Public Safety Communications Research (PSCR) Division of the National Institute for Standards and Technology (NIST), an agency of the U.S. Department of Commerce (DOC)

This repository was inspired by discussions and work conducted in the Video Quality Experts Group ([VQEG](https://www.its.bldrdoc.gov/vqeg/vqeg-home.aspx)), especially the efforts of the No Reference Metrics (NORM) project and the Video and Image Models for consumer content Evaluation (VIME) project.

## License

[License](License) — software disclaimer / release 