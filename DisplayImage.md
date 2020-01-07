# MATLAB functions `display_xyt.m` and `display_color_xyt.m`

```
DISPLAY_XYT
 Display a greyscale (luma) image or video from memory to the screen.  
 Image coordinates are x (horizontal), y (vertical), and t (time).  
SYNTAX
 display_xyt(y)
SEMANTICS
 Open a new window and display luma image Y, using square pixels and pixel-for-pixel display.
```

```
DISPLAY_COLOR_XYT
 Display a color image or video from memory to the screen.  
SYNTAX
 display_xyt(y, cb, cr)
SEMANTICS
 Open a new window and display color (YCbCr) image using square pixels and pixel-for-pixel display.
```

## Usage

* Image planes (`y`, `cb`, and `cr`) must have coordinates (row,col,time).  
* No attempt is made to play videos at the correct speed.
* Functions assume 8-bit display. `y` range must be [0..255]. `cb` and `cr` range must be [-128..127].

## Options

## Subplot

To display the image within the current figure, use the 'subplot' flag. The image will be scaled to the available area, ignoring aspect ratio.
```
figure(1)
display_xyt(y, 'subplot')
figure(2)
subplot(2,1,1)
display_color_xyt(y, cb, cr 'subplot')
```

## Video Format
By default, videos are assumed to be progressive. To correctly play interlaced videos, specify the 'interlace_lower_field_first` or 'interlace_upper_field_first` flag.
```
display_xyt(y, 'interlace_lower_field_first`);
display_xyt(y, 'interlace_upper_field_first`);
```

## Zoom
Optional flags exist to zoom the video or image by a power of two: 2, 4, 8, 16, or 32. For example,
```
display_xyt(y, 'zoom2`);
display_xyt(y, 'zoom16`);
```

## Slow Motion
Specify the 'slowmo' flag to play one frame each second, beeping after each frame.
```
display_xyt(y, 'slowmo');
```
