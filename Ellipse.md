## _Parameters:_ 
>  Ellipse **X**, **Y**, **RadiusX**, RadiusY  

(**bold** = required)
```ini
Image = Ellipse 300,300,50 | Color 50,50,50
Image2 = Ellipse 600,240,300,120 | StrokeWidth 10
```

# Modifiers:
## `Canvas`
_Parameter:_  
>Canvas **Width**, **Height**  

Define shape region. Any pixel exceeds this region is cutoff.  
  
```ini
Image = Ellipse 50,50,20 | Canvas 80,80
```  
## `Offset` *Default:* 0,0
_Parameter:_  
>Offset **X**, **Y**  

Change origin coordinate.

## `Rotate` *Default:* 0
_Parameter:_  
>Rotate **Degree**  

Rotate coordinate.
 
## `Color` *Default:* 255,255,255
_Parameter:_  
>Color **ColorValue**  

Fill shape color. Check out [Color formats](https://github.com/khanhas/MagickMeter/wiki#color-formats). 

## `StrokeWidth` *Default:* 0
_Parameter:_  
>StrokeWidth **Width**  

Define stroke width.  

## `StrokeColor` *Default:* 0,0,0
_Parameter:_  
>StrokeColor **ColorValue**  

Define stroke color. Check out [Color formats](https://github.com/khanhas/MagickMeter/wiki#color-formats). 

## `StrokeAlign` *Default:* Center
_Parameter:_  
>StrokeAlign **AlignType**  

Change Stroke alignment. Valid **AlignType** values:  
- `Center`
- `Outside`
- `Inside`

## `AntiAlias` *Default:* 1
_Parameter:_ 
>AntiAlias **IsAntiAlias**  

Set `IsAntiAlias` to 0 to turn off border smoothing.