## _Parameters:_ 
>  Text **String**  

  Add **String** to current canvas.

```ini
Image = Text I am A String
```

# Modifiers:  
## `Canvas`  
*Parameters:*   
> Canvas **Width**, **Height**  

Define text region. Any pixel exceeds this region is cutoff.  

```ini
Image = Text Example String 1 | Canvas 800,400`  
Image2 = Text Example String 2 | Canvas #CurrentConfigWidth#,([HeaderHeight] * 2)
```  

## `Offset` *Default:* 0,0
*Parameters:*   
> Offset **OffsetX**, **OffsetY**  

Change text position.  
  
## `Align` *Default:* LeftTop
*Parameter:*   
> Align **Alignment**  

Horizontal and vertical alignment of the string within the meter. Valid values are:
- `LeftTop` (or `Left`),  
- `LeftCenter`,  
- `LeftBottom`,  
- `RightTop` (or `Right`),  
- `RightCenter`,  
- `RightBottom`,  
- `CenterTop` (or `Center`),  
- `CenterCenter`,  
- `CenterBottom`  

## `Face` *Default:* Arial
*Parameter:*   
> Face **FontName/@FontFileName/FontPath**  

Use a font for your string. It can be:
- Installed font family name. 
```ini
Image = Text Me Me | Face Comic Sans Ms | ...
```
- Font file in YourSkinFolder\\@Resources\\Fonts folder. 
```ini
Image = Text Big | Face @Avantgarde.ttf | ...
```
- Direct link to font file. Not recommend for publishing skin.
```ini
Image = Text Boy | Face F:\FontCollection\Elegant Lux Mager.otf | ... 
```

## `Size` *Default:* 30
*Parameter:*   
> Size **Value**  

Text size.  
  
```ini
Image = Text String 1 | Size 80
Image2 = Text String 2 | Size (20*#Scale#) 
```

## `LineSpacing`
*Parameter:*   
> LineSpacing **Value**  

Text inter-line spacing.

## `WordSpacing`
*Parameter:*   
> WordSpacing **Value**  

Text inter-word spacing.

## `TextKerning`
*Parameter:*   
> TextKerning **Value**    

Text inter-character kerning.

## `Case` *Default:* None
*Parameter:*   
> Case **CaseType**  

Valid `CaseType` value:
- `None`
- `Upper`
- `Lower`
- `Proper` 

## `Color` *Default:* 255,255,255
*Parameter:*   
> Color **ColorValue**  

Text color. Check out [Color formats](https://github.com/khanhas/MagickMeter/wiki#color-formats). 
  
`Color 180,0,50`  
`Color 65,255,30,(255 * #Time# / 60)`  
`Color 5050ff`  

## `BackgroundColor` *Default:* 0,0,0,0
*Parameter:*   
> BackgroundColor **ColorValue**  

Text undercolor box. Check out [Color formats](https://github.com/khanhas/MagickMeter/wiki#color-formats). 

## `Weight` *Default:* 400
Choose font weight, only available for installed fonts. Valid values:
- `100` - Thin (Hairline)
- `200` - Extra Light (Ultra Light)
- `300` - Light
- `400` - Regular (Normal)
- `500` - Medium
- `600` - Semi Bold (Demi Bold)
- `700` - Bold
- `800` - Extra Bold (Ultra Bold)
- `900` - Black (Heavy)
- `950` - Extra Black (Ultra Black)  
  
Eg: `Weight 600`
 
## `Style` *Default:* Normal
Choose font style. Valid values:
- `Normal`
- `Italic`
- `Olique`  
  
Eg: `Style Italic`

## `StrokeWidth` *Default:* 0
_Parameter:_  
>StrokeWidth **Width**  

Define stroke width.  

## `StrokeColor` *Default:* 0,0,0
_Parameter:_  
>StrokeColor **ColorValue**  

Define stroke color. Check out [Color formats](https://github.com/khanhas/MagickMeter/wiki#color-formats). 

## `ClipStringW` *Default:* 0
_Parameter:_  
>ClipStringW **Width**  

Sets a maximum width for text. String that overflows this width are put in new line.

## `ClipStringH` *Default:* 0
_Parameter:_  
>ClipStringH **Height**  

Sets a maximum height for text. String that overflows this height are clipped and an ellipsis is added at the end.  
**Note:** No matter how small `ClipStringH` value is, text always maintain at least 1 line.

## `ClipStringLine` *Default:* 0
_Parameter:_  
>ClipStringLine **Lines**  

Sets a maximum line for text.  
This modifiers works the same as `ClipStringH`. It clip text quickly basing on number of lines, so you do not have to calculate total lines height for `ClipStringH`.  
**Note:** If `ClipStringH` and `ClipStringLine` are both set, `ClipStringH` clips the text first then `ClipStringLine` are applied.  

## `Skew` *Default:* 0,0
_Parameter:_  
>Skew **SkewX**, **SkewY**  

Skew to use in X or Y axis when annotating with text or drawing.

## `AntiAlias` *Default:* 1
Set to `0` to turn off edge smoothing.