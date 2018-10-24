## _Parameters:_ 
> Rectangle **X**, **Y**, **Width**, **Height**, CornerRadiusX, CornerRadiusY

### Custom round corners:  
> Rectangle **X**, **Y**, **Width**, **Height**; Corner1, Corner2, Corner3, Corner4

4 corners have same **Corner1** radius:  
> Rectangle **X**, **Y**, **Width**, **Height**; Corner1

Top left and Right bottom corners have **Corner1** radius, Top Right and Bottom Left corners have **Corner2** radius:  
> Rectangle **X**, **Y**, **Width**, **Height**; Corner1, Corner2

Top Left has **Corner1** radius, Top Right and Bottom Left have **Corner2** radius, Bottom Right has **Corner3** radius:  
> Rectangle **X**, **Y**, **Width**, **Height**; Corner1, Corner2, Corner3

(**bold** = required)

Examples:
```ini
Image = Rectangle 300,400,-200,200 | Color hsl(300,30,50)
Image2 = Rectangle 10,10,600,200,20 | StrokeWidth 5 | StrokeColor FF5050
Image3 = Rectangle 10,420,600,200; 20,60,40,50
```

# Modifiers:

- [`AntiAlias`](https://github.com/khanhas/MagickMeter/wiki/Rectangle#antialias)
- [`Canvas`](https://github.com/khanhas/MagickMeter/wiki/Rectangle#canvas)
- [`Color`](https://github.com/khanhas/MagickMeter/wiki/Rectangle#color)
- [`Offset`](https://github.com/khanhas/MagickMeter/wiki/Rectangle#offset)
- [`Rotate`](https://github.com/khanhas/MagickMeter/wiki/Rectangle#rotate)
- [`StrokeAlign`](https://github.com/khanhas/MagickMeter/wiki/Rectangle#strokealign)
- [`StrokeColor`](https://github.com/khanhas/MagickMeter/wiki/Rectangle#strokecolor)
- [`StrokeWidth`](https://github.com/khanhas/MagickMeter/wiki/Rectangle#strokewidth)

## `AntiAlias`
_Default:_ 1  
_Parameter:_ 
>AntiAlias **IsAntiAlias**  

Set `IsAntiAlias` to 0 to turn off border smoothing.

## `Canvas`
_Parameter:_  
>Canvas **Width**, **Height**  

Define shape region. Any pixel exceeds this region is cutoff.  
  
```ini
Image = Rectangle 10,10,600,200 | Canvas 80,80
```  
## `Color`
_Default:_ 255,255,255  
_Parameter:_  
>Color **ColorValue**  

Fill shape color. Check out [Color formats](https://github.com/khanhas/MagickMeter/wiki#color-formats). 

## `Offset`
_Default:_ 0,0  
_Parameter:_  
>Offset **X**, **Y**  

Change origin coordinate.

## `Rotate`
_Default:_ 0  
_Parameter:_  
>Rotate **Degree**  

Rotate coordinate.
 
## `StrokeAlign`
_Default:_ Center  
_Parameter:_  
>StrokeAlign **AlignType**  

Change Stroke alignment. Valid **AlignType** values:  
- `Center`
- `Outside`
- `Inside`

## `StrokeColor`
_Default:_ 0,0,0,0  
_Parameter:_  
>StrokeColor **ColorValue**  

Define stroke color. Check out [Color formats](https://github.com/khanhas/MagickMeter/wiki#color-formats). 

## `StrokeWidth`
_Default:_ 0  
_Parameter:_  
>StrokeWidth **Width**  

Define stroke width.  
