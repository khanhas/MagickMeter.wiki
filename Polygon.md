## _Parameters:_ 
> Polygon **X**, **Y**, **Side**, **RadiusX**, *RadiusY*, OffsetDegree, CornerRadius

> Polygon **X**, **Y**, **Side**, **RadiusX**, *RadiusY*, OffsetDegree; CornerRadius1, CornerRadius2,...

(**bold** = required, *italic* = skippable)

To use custom round corner, amount of **CornerRadiusN** needs to be equal number of **Side**

Example:
```ini
;Create a hexagon with 80px radius
Image = Polygon 100,400,6,80 | Color 133,214,92
;Create a 100px radius triangle with 20px corner radius
Image2 = Polygon 400,400,3,100,100,0,20 | StrokeWidth 5 | StrokeColor FF5050
;Create a 120px radius pentagon with 40px corner radius and offset 45 degrees
Image3 = Polygon 700,400,5,120,120,45,40 | Color 60,60,200 | StrokeWidth 3 | StrokeColor 100,100,200
;Create a 150px radius hexagon with custom round corners
Image4 = Polygon 1000,400,6,120,120; 10,30,50,70,90,110 | Color FFA53E
```

![PolygonDemo](https://i.imgur.com/CBd4XnC.png)

# Modifiers:

- [`AntiAlias`](https://github.com/khanhas/MagickMeter/wiki/Polygon#antialias)
- [`Canvas`](https://github.com/khanhas/MagickMeter/wiki/Polygon#canvas)
- [`Color`](https://github.com/khanhas/MagickMeter/wiki/Polygon#color)
- [`Offset`](https://github.com/khanhas/MagickMeter/wiki/Polygon#offset)
- [`Rotate`](https://github.com/khanhas/MagickMeter/wiki/Polygon#rotate)
- [`StrokeAlign`](https://github.com/khanhas/MagickMeter/wiki/Polygon#strokealign)
- [`StrokeColor`](https://github.com/khanhas/MagickMeter/wiki/Polygon#strokecolor)
- [`StrokeWidth`](https://github.com/khanhas/MagickMeter/wiki/Polygon#strokewidth)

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
