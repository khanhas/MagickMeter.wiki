## _Parameters:_ 
> Rectangle **X**, **Y**, **Width**, **Height**, CornerRadiusX, CornerRadiusY   

(**bold** = required)
```ini
Image = Rectangle 300,400,-200,200 | Color hsl(300,30,50)
Image2 = Rectangle 10,10,600,200,20 | StrokeWidth 5 | StrokeColor FF5050
```

# Modifiers:
## `Canvas` *Default:* 600,600
Define shape region. Any pixel exceed this region is cutoff.  
  
```ini
Image = Ellipse 50,50,20 | Canvas 80,80
```  
  
## `Color` *Default:* 0,0,0,1
Fill shape color. Check out !(Color)[Color format]. 

```ini
Image = Ellipse 50,50,20 | Color 67492450
```

## `StrokeWidth` *Default:* 0
Define stroke width.  
  
```ini
Image = Ellipse 50,50,20 | StrokeWidth 20
```

## `StrokeColor` *Default:* 0,0,0,0
Define stroke color.  
  
```ini
Image = Ellipse 50,50,20 | StrokeWidth 5 | StrokeColor 67492450
```
