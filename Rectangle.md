## _Parameters:_ 
> Rectangle **X**, **Y**, **Width**, **Height**, CornerRadiusX, CornerRadiusY   

(**bold** = required)
```ini
Image = Rectangle 300,400,-200,200 | Color hsl(300,30,50)
Image2 = Rectangle 10,10,600,200,20 | StrokeWidth 5 | StrokeColor FF5050
```

# Modifiers:
## `Canvas`
_Parameter:_  
>Canvas **Width**, **Height**  

Define shape region. Any pixel exceeds this region is cutoff.  
  
```ini
Image = Rectangle 10,10,600,200 | Canvas 80,80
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

## `StrokeColor` *Default:* 0,0,0,0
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