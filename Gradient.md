## _Parameters:_ 
>  Gradient **Type**

Valid `Type` value:  
- `Linear`
- `Radial`  

# Modifiers:

- [`ColorList`](https://github.com/khanhas/MagickMeter/wiki/Gradient/#colorlist)
- [`Canvas`](https://github.com/khanhas/MagickMeter/wiki/Gradient/#canvas)
- [`GradientAngle`](https://github.com/khanhas/MagickMeter/wiki/Gradient/#gradientangle)
- [`GradientRadii`](https://github.com/khanhas/MagickMeter/wiki/Gradient/#gradientradii)
- [`GradientVector`](https://github.com/khanhas/MagickMeter/wiki/Gradient/#gradientvector)
- [`SpreadType`](https://github.com/khanhas/MagickMeter/wiki/Gradient/#spreadtype)

## `ColorList`  
_Parameter:_  
>ColorList **OptionName**  

Gradients must be defined in a separate named option, `OptionName`, with a series of Color codes, a ; semi-colon, and a Percentage from 0.0 to 1.0 to define the position of the color in the gradient. Each series of Color ; Percentage are separated by a | pipe character.
```ini
Image = Gradient Linear | ColorList CustomGradient
CustomGradient = 255,0,0 ; 0 | 0,255,0 ; 0.5 | 0,0,255 ; 1
```

## `Canvas`
_Default:_ 600,600  
_Parameter:_  
>Canvas **Width**, **Height**  

Define gradient region.
## `GradientAngle` *Default:* 0
_Parameter:_  
>GradientAngle **Degree**

## `GradientRadii`
_Parameter:_  
>GradientRadii **RadiiX**,**RadiiY**

Adjust size of radial gradient.

## `GradientVector`
_Parameter:_  
>GradientVector **X1**,**Y1**,**X2**,**Y2**

Alternative and more advanced way to define gradient direction by using 2 control points. `GradientAngle` overrides this modifier if it is defined.

## `SpreadType`
_Default:_ 1  
_Parameter:_  
>SpreadType **Type**

Valid `Type` values:
- `1` - Pad spread
- `2` - Reflect spread
- `3` - Repeat spread
