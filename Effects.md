Add special effects like blur, flip, implode,... to image.
  
## `AdaptiveBlur` 
*Parameters:*
> AdaptiveBlur Radius, Sigma

Adaptive-blur image with specified blur factor.  
`Radius` parameter specifies the radius of the Gaussian, in pixels, not counting the center pixel.  
`Sigma` parameter specifies the standard deviation of the Laplacian, in pixels.  

## `Blur` 
*Parameters:*
> Blur Radius, Sigma

Blur image with specified blur factor.  
`Radius` parameter specifies the radius of the Gaussian, in pixels, not counting the center pixel.  
`Sigma` parameter specifies the standard deviation of the Laplacian, in pixels.  

## `GaussianBlur` 
*Parameters:*
> GaussianBlur Radius, Sigma

Gaussian blur image.  
The number of neighbor pixels to be included in the convolution mask is specified by `Radius`.  
The standard deviation of the gaussian bell curve is specified by `Sigma`.  

## `RotationalBlur` 
*Parameter:*
> RotationalBlur Angle

Rotational blur image.
`Angle` is in degree.

## `MotionBlur` 
*Parameters:*
> MotionBlur Radius, Sigma, Angle

Motion blur image with specified blur factor
`Radius` parameter specifies the radius of the Gaussian, in pixels, not counting the center pixel.  
`Sigma` parameter specifies the standard deviation of the Laplacian, in pixels.  
`Angle` (in degree) parameter specifies the angle the object appears to be comming from (zero degrees is from the right).  

## `Noise` 
*Parameters:*
> Noise Density, Type

Add noise to image with specified noise type
Valid `Type` values:
- `1` - Uniform Noise
- `2` - Gaussian Noise
- `3` - Multiplicative Gaussian Noise
- `4` - Impulse Noise
- `5` - Laplacian Noise
- `6` - Poisson Noise
- `7` - Random Noise

## `Shadow` 
*Parameters:*
> Shadow PercentAlpha, Sigma, OffsetX, OffsetY

Simulate an image shadow.  
`PercentAlpha` specified opaque of shadow. Valid values: `0` (totally transparent) to `100` (totally visible).   
`OffsetX`, `OffsetY` specified distance of shadow from image.

## `Resize` 
*Parameters:*
> Resize Width, Height

Resize image to specified size.

## `AdaptiveResize` 
*Parameters:*
> AdaptiveResize Width, Height

This is shortcut function for a fast interpolative resize using mesh interpolation.  It works well for small resizes of less than +/- 50% of the original image size.  For larger resizing on images a full filtered and slower resize function should be used instead.

## `Scale` 
*Parameters:*
> Scale Width, Height

## `Scale` 
*Parameter:*
> Scale Percent%

Resize image by using simple ratio algorithm.  
You can either specify in 2 parameters `Width` and `Height` or 1 parameter `Percent` with percent sign.  
`Scale 1920,300`  
`Scale 10% | Scale 1000%`  

## `Crop` 
*Parameters:*
> Crop X, Y, W, H, Origin

Crops out and uses a defined part of the image.  
`Origin` is optional and can be set to one of the following:
- `1` - Top left (default)  
- `2` - Top right  
- `3` - Bottom right  
- `4` - Bottom left  
- `5` - Center  

Eg:  
`Crop -50,-30,100,60,5`
Start at the Origin of 5 or "Center". Then move -50 pixels left (negative number is left, positive number is right) and -30 pixels up (negative number is up, positive number is down). Then capture 100 pixels of width, and 60 pixels of height, and that is the new image. This will crop and use 100 X 60 pixels of the center of the image.


## `Implode` 
*Parameter:*
> Implode Factor 

A special effect usually be used in deep fried memes.

## `Spread` 
*Parameters:*
> Spread Amount

Spread pixels randomly within image by specified amount.

## `Swirl` 
*Parameters:*
> Swirl Angle

Image pixels are rotated by degrees.

## `Equalize` *No parameter*
Histogram equalization.

## `Enhance` *No parameter* 
Minimize noise.

## `Despeckle` *No parameter* 
Reduce speckle noise.

## `Transpose` *No parameter* 
Creates a horizontal mirror image by reflecting the pixels around the central y-axis while rotating them by 90 degrees.

## `Transverse` *No parameter* 
Creates a vertical mirror image by reflecting the pixels around the central x-axis while rotating them by 270 degrees.
## `Flip` *No parameter* 
Reflect each scanline in the vertical direction.

## `Flop` *No parameter* 
Reflect each scanline in the horizontal direction.

