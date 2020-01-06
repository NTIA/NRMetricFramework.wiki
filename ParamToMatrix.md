# MATLAB function `paramToMatrix.m`

## Inline Documentation

```
PARAMTOMATRIX

  Function that returns the MOS scores in a 1 * N matrix named Y and also a
  matrix of features in a N * M matrix named X. The function can also
  export the matrices as training and testing datasets using optional
  string parameters.


Syntax:

[Xtrain, Xtest, ytrain, ytest] = paramToMatrix(Example_Dataset, [NR_pars1, NR_pars2, NR_pars3, ...]
, [Parm1, Param2, ...], "none", "none")

[Xtrain, Xtest, ytrain, ytest] = paramToMatrix(Example_Dataset, [NR_pars1, NR_pars2, NR_pars3, ...]
, [Parm1, Param2, ...], "csv", "test.csv")

[Xtrain, Xtest, ytrain, ytest] = paramToMatrix(Example_Dataset, [NR_pars1, NR_pars2, NR_pars3, ...]
, [Parm1, Param2, ...], "excel", "test.xls")

Semantics:

  This function internally combines values as a matrix and then exports 
  out the columns as X and Y accordingly. This function is intended to 
  export parameter data and mos  data into matrix form for the user. 
  This is mainly because it is standard to manipulate training and response 
  data in matrix form. Furthermore, this  function can be used with 
  MATLAB's writematrix.m function to export any feature  and reponse matrix 
  into a csv file. Then the csv can be read by any other programming 
  language/framework of the user's choice.

  We note that the function returns four matrices. Xtrain, Xtest, ytrain
  and ytest. This is to facilitate proper seperation of trianing and
  testing data.

Arguments

   dataset: The dataset from which all param_structs are computed from.

   [NR_pars1, NR_pars2, ... NR_parsN]: The array of parameter structures (usually named NRpars)
   that are being considered.

   [Param1, Param2, Param3 ...]: The array of strings which correspond to the desired
   parameters within the param_structs array. Input as an empty array ([])
   if all parameters in all structs are desired.
   dataset: The dataset from which all param_structs are computed from.

   format: The format the user would like to export the matrices as.
   Options are "csv" and "excel" for csv and excel files respectively. The
   user can also input "none" if no exporting is neccesary

   fname: The filename the user would like to export the matrices as. If
   the option "none" is inputted, this parameter does not matter. If "csv"
   is chosen, then the prefixes "test_" and "train_" will be prepended.

Output

  Xtrain: The feature matrix for training
  Xtest: The feature matrix for testing
  ytrain: The MOS vector for training
  ytest: The MOS vector for testing

```

# Usage

`paramToMatrix` is intended to accommodate different user preferences for model building and to leverage MATLAB's full statistical modeling libraries. `paramToMatrix` converts a given data set and multiple parameter structures calculated from that dataset into four matrices. These matrices can then be used by any other MATLAB libraries or can be exported using the optional string arguments to either Excel or CSV formats respectively. This is intended
to facilitate model development in other frameworks and programming languages.


## Details

`paramToMatrix` works generally by iteratively building a matrix from each NR_pars by pulling
out the data for each parameter and appending the data as a column in the matrix. The MOS scores are pulled 
directly from the dataset structure and is returned as a vector. 

`paramToMatrix` will also read from the dataset structure whether the corresponding row is training or verification
data. Verification and testing are used interchangeably in the documentation. The resulting X and y matrices are then split and returned as `Xtrain, Xtest, ytrain, ytest` respectively. This is done to facilitate proper procedures for training and testing models. 

The user is expected to use the training matrices to train the model and the testing matrices to verify the model.

We note that the only mechanism the function uses to ensure ordering of the MOS scores and the features in the matrices is the order they are presented in the parameter structures and the dataset structures. Therefore, the user should take care to ensure these two fields are properly aligned. Additionally the function maintains a hashmap to maintain ordering between MOS and features by hashing on the file name.

See [import_dataset](ImportDataset) and [Demo1](Demo1) for more details on importing data sets and MOS scores.
