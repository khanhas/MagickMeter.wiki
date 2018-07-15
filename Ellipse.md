## _Parameters:_ 
>  Ellipse **X**, **Y**, **RadiusX**, RadiusY  

(**bold** = required)
```ini
Image = Ellipse 300,300,50 | Color 50,50,50
Image2 = Ellipse 600,240,300,120 | StrokeWidth 10
```

# Modifiers:

- [`AntiAlias`](https://github.com/khanhas/MagickMeter/wiki/Ellipse#antialias)
- [`Canvas`](https://github.com/khanhas/MagickMeter/wiki/Ellipse#canvas)
- [`Color`](https://github.com/khanhas/MagickMeter/wiki/Ellipse#color)
- [`Offset`](https://github.com/khanhas/MagickMeter/wiki/Ellipse#offset)
- [`Rotate`](https://github.com/khanhas/MagickMeter/wiki/Ellipse#rotate)
- [`StrokeAlign`](https://github.com/khanhas/MagickMeter/wiki/Ellipse#strokealign)
- [`StrokeColor`](https://github.com/khanhas/MagickMeter/wiki/Ellipse#strokecolor)
- [`StrokeWidth`](https://github.com/khanhas/MagickMeter/wiki/Ellipse#strokewidth)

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
Image = Ellipse 50,50,20 | Canvas 80,80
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
_Default:_ 0,0,0  
_Parameter:_  
>StrokeColor **ColorValue**  

Define stroke color. Check out [Color formats](https://github.com/khanhas/MagickMeter/wiki#color-formats). 

## `StrokeWidth`
_Default:_ 0  
_Parameter:_  
>StrokeWidth **Width**  

Define stroke width.  
