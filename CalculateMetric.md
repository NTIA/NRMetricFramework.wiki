# MATLAB Function `calculate_metric.m`

```
Inline Documentation:
  CALCULATE_METRIC_STRUCT
    A function that calculates a metric from several NRpars. 

  Syntax:

    return_struct = calculate_metric(pending_calc_struct);

  Semantics:

   The function Takes a pending_calculation_metric_struct which comes from
   load_pending_metric_struct.m. That function does all the input
   validation before this function is run. This function 'executes' the recipe
   in the pending_calculation_metric_struct.m. 

   pending_calculation_metric_struct: output from load_pending_metric_struct.m

Output

   Metric_Struct - A Structure that contains the name of the data sets used in the computation, the vector of 
   coefficients corresponding to each feature and the parameters used to calculate the metric.

```
## Usage

This function is intended to calculate a metric from a number of NRpars. This function is part of the provided API that was mentioned in [Demo #2](Demo2) and is intended to be used in conjunction with [load_pending_metric_struct](LoadPendingMetricStruct).

## Details

The input to calculate_metric should be the output for [load_pending_metric_struct](LoadPendingMetricStruct) The function will preform validation and wrangle the data into the appropriate state for calculate_metric.m.

Calculate_Metric returns a No-Reference Metric in the form of a Matlab structure with metadata and coefficient data. The most important field in the whole structure is the coefficients field, which represents the entire model. Then Matrix Multiplication can leveraged to produce metric results from an input vector.

Internally, MLR and Multiple Logistic Regression are run using Matlab's `regress` and `mnrfit` methods. Documentation for those methods are available in the MATLAB documentation. 

In terms of actual data wrangling, calculate_metric.m appends a constant vector to the front of the calculated feature matrices to provide a constant term in regressions. Further, if the will_search flag has been appropriately set, the code will execute forward selection with Pearson Residuals as the criteria to calculate the appropriate parameters to be used in regression.  
