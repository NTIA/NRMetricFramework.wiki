# MATLAB function rgb2ycbcr_double

## Inline Documentation
```
 RGB2YCBCR_DOUBLE
   Convert image from RGB space into YCbCr space
 SYNTAX
   [ycbcr] = rgb2ycbcr_double(rgb);
   [y, cb, cr] = rgb2ycbcr_double(r,g,b);
   [...] = rgb2ycbcr_double(...,'Flag',...);
 DESCRIPTION
  Takes 'rgb', an (M,N,3) RGB double precision image, and converts 
  'rgb' into an YCbCr image, 'ycbcr'.  Alternately, each image plane may 
  be passed separately, in 'r', 'g' and 'b' input arguments.  
  By default, the return image format will be the same as the input image 
  format (i.e., one variable vs each plane separately)

  Nominal input Y values are on [16,235] and nominal input Cb and Cr values 
  are on [16,240].  RGB values are on [0,255].  This routine does not
  round final RGB values to the nearest integer.
  
  The following optional arguments may be specified: 
 
  '128'    Return Cb and Cr values on a range from -128 to 127. 
           By default, Cb and Cr range from [0..255]
  'img'    Input variable 'rgb' is in 'img' format, as per imread
           (i.e., [0..1] instead of [0..255]
  'ycbcr'  Return matrix size (M,N,3), where (:,:,1) contains the Y
           plane, (:,:,2) Cb, and (:,:,3) Cr.
  'y_cb_cr' Return Y, Cb and Cr planes in three separate variables, 
           each size (M,N).


   Reference: 
     Charles Poynton ColorFAQ.pdf (page 15), available from www.poynton.com.
```

## Usage

Pass this function a RGB image either as an n x m x 3 array of as three separate nxm arrays. This difference in input must be specified with the 'rgb' flag or the 'r', 'g', and 'b' flags separately to identify each color dimension:
```
>> ycbcr_image = rgb2ycbcy_double('rgb', nxmx3);
>> ycbcr_image = rgb2ycbcy_double('r', nxmr, 'g', nxmg, 'b', nxmb);
```

## Details
Read the inline function documentation for information on the other option.

