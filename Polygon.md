## _Parameters:_ 
> Polygon **X**, **Y**, **Side**, **RadiusX**, RadiusY, CornerRadius, OffsetDegree   

(**bold** = required)
```ini
;Create a hexagon with 150px radius
Image = Polygon 400,400,6,150 | Color hsl(100,60,60)
;Create a 100px radius triangle with 20px corner radius
Image2 = Polygon 100,400,3,100,100,20 | StrokeWidth 5 | StrokeColor FF5050
;Create a 120px radius pentagon with 40px corner radius and offset 45 degrees
Image3 = Polygon 700,400,5,120,120,40,45 | Color 60,60,200 | StrokeWidth 3 | StrokeColor 100,100,200
```

![PolygonDemo](https://i.imgur.com/aFafNkq.png)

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