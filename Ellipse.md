## _Parameters:_ 
>  Ellipse **X**, **Y**, **RadiusX**, RadiusY  

(**bold** = required)
```ini
Image = Ellipse 300,300,50 | Color 50,50,50
Image2 = Ellipse 600,240,300,120 | StrokeWidth 10
```

# Modifiers:
## `Canvas` *Default:* 600,600
_Parameter:_  
>Canvas **Width**, **Height**  

Define shape region. Any pixel exceed this region is cutoff.  
  
```ini
Image = Ellipse 50,50,20 | Canvas 80,80
```  
## `Move` *Default:* 0,0
_Parameter:_  
>Move **X**, **Y**  

Change origin coordinate.

## `Rotate` *Default:* 0
_Parameter:_  
>Rotate **Degree**  

Rotate coordinate.
 
## `Color` *Default:* 255,255,255
_Parameter:_  
>Color **ColorValue**  

Fill shape color. Check out ![Color](Color format). 

## `StrokeWidth` *Default:* 0
_Parameter:_  
>StrokeWidth **Width**  

Define stroke width.  

## `StrokeColor` *Default:* 0,0,0,0
_Parameter:_  
>StrokeColor **ColorValue**  

Define stroke color. Check out ![Color](Color format). 

## `StrokeAlign` *Default:* Center
_Parameter:_  
>StrokeAlign **AlignType**  

Change Stroke alignment. Valid **AlignType** values:  
- `Center`
- `Outside`
- `Inside`
