## _Parameters:_ 
>  Text **String**  

  Add **String** to current canvas.

```ini
Image = Text I am A String
```

# Modifiers:  

- [`Align`](https://github.com/khanhas/MagickMeter/wiki/Text#align)
- [`AntiAlias`](https://github.com/khanhas/MagickMeter/wiki/Text#antialias)
- [`BackgroundColor`](https://github.com/khanhas/MagickMeter/wiki/Text#backgroundcolor)
- [`Canvas`](https://github.com/khanhas/MagickMeter/wiki/Text#) canvas 
- [`Case`](https://github.com/khanhas/MagickMeter/wiki/Text#case)
- [`ClipStringH`](https://github.com/khanhas/MagickMeter/wiki/Text#clipstringh)
- [`ClipStringLine`](https://github.com/khanhas/MagickMeter/wiki/Text#clipstringline)
- [`ClipStringW`](https://github.com/khanhas/MagickMeter/wiki/Text#clipstringw)
- [`Color`](https://github.com/khanhas/MagickMeter/wiki/Text#color)
- [`Face`](https://github.com/khanhas/MagickMeter/wiki/Text#face)
- [`LineSpacing`](https://github.com/khanhas/MagickMeter/wiki/Text#linespacing)
- [`Offset`](https://github.com/khanhas/MagickMeter/wiki/Text#offset)
- [`Size`](https://github.com/khanhas/MagickMeter/wiki/Text#size)
- [`Skew`](https://github.com/khanhas/MagickMeter/wiki/Text#skew)
- [`StrokeColor`](https://github.com/khanhas/MagickMeter/wiki/Text#strokecolor)
- [`StrokeWidth`](https://github.com/khanhas/MagickMeter/wiki/Text#strokewidth)
- [`Style`](https://github.com/khanhas/MagickMeter/wiki/Text#style)
- [`TextKerning`](https://github.com/khanhas/MagickMeter/wiki/Text#textkerning)
- [`Weight`](https://github.com/khanhas/MagickMeter/wiki/Text#weight)
- [`WordSpacing`](https://github.com/khanhas/MagickMeter/wiki/Text#wordspacing)

## `Align`
_Default:_ LeftTop  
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

## `AntiAlias`
_Default:_ 1  
Set to `0` to turn off edge smoothing.

## `BackgroundColor`
_Default:_ 0,0,0,0  
*Parameter:*   
> BackgroundColor **ColorValue**  

Text undercolor box. Check out [Color formats](https://github.com/khanhas/MagickMeter/wiki#color-formats). 

## `Canvas`  
*Parameters:*   
> Canvas **Width**, **Height**  

Define text region. Any pixel exceeds this region is cutoff.  

```ini
Image = Text Example String 1 | Canvas 800,400`  
Image2 = Text Example String 2 | Canvas #CurrentConfigWidth#,([HeaderHeight] * 2)
```  

## `Case`
_Default:_ None  
*Parameter:*   
> Case **CaseType**  

Valid `CaseType` value:
- `None`
- `Upper`
- `Lower`
- `Proper` 

## `ClipStringH`
_Default:_ 0  
_Parameter:_  
>ClipStringH **Height**  

Sets a maximum height for text. String that overflows this height is clipped and an ellipsis is added at the end.  
**Note:** No matter how small `ClipStringH` value is, text always maintain at least 1 line.  
Example:
```ini
Image = Text The Triumph of Cleopatra is an oil painting by English artist William Etty. | ClipStringW 500 | Face Bahnschrift | Size 40
Image2 = Text The Triumph of Cleopatra is an oil painting by English artist William Etty. | ClipStringW 500 | ClipStringH 150 | Face Bahnschrift | Size 40 | Offset 550,0
```
![ClipstringHDemo](https://i.imgur.com/lVs4ttA.png)

## `ClipStringLine`
_Default:_ 0  
_Parameter:_  
>ClipStringLine **Lines**  

Sets a maximum line for text.  
This modifiers works the same as `ClipStringH`. It clips text quickly basing on number of lines, so you do not have to calculate total lines height for `ClipStringH`.  
**Note:** If `ClipStringH` and `ClipStringLine` are both set, `ClipStringH` clips the text first then `ClipStringLine` are applied.  

Example:
```ini
Image = Text The Triumph of Cleopatra is an oil painting by English artist William Etty. | ClipStringW 500 | Face Bahnschrift | Size 40
Image2 = Text The Triumph of Cleopatra is an oil painting by English artist William Etty. | ClipStringW 500 | ClipStringLine 3 | Face Bahnschrift | Size 40 | Offset 550,0
Image3 = Text The Triumph of Cleopatra is an oil painting by English artist William Etty. | ClipStringW 500 | ClipStringLine 2 | Face Bahnschrift | Size 40 | Offset 1100,0
```
![ClipstringLineDemo](https://i.imgur.com/HnyuJOr.png)

## `ClipStringW`
_Default:_ 0  
_Parameter:_  
>ClipStringW **Width**  

Sets a maximum width for text. String that overflows this width is put in new line.  
Example:
```ini
Image  = Text The Triumph of Cleopatra is an oil painting by English artist William Etty. | Face Bahnschrift | Size 40
Image2 = Text The Triumph of Cleopatra is an oil painting by English artist William Etty. | ClipStringW 500 | Face Bahnschrift | Size 40 | Offset 0,100
```
![ClipstringWDemo](https://i.imgur.com/okgUaV2.png)

## `Color`
_Default:_ 255,255,255  
*Parameter:*   
> Color **ColorValue**  

Text color. Check out [Color formats](https://github.com/khanhas/MagickMeter/wiki#color-formats). 
  
`Color 180,0,50`  
`Color 65,255,30,(255 * #Time# / 60)`  
`Color 5050ff`  

## `Face`
_Default:_ Arial  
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

## `LineSpacing`
*Parameter:*   
> LineSpacing **Value**  

Text inter-line spacing.

Example:
```ini
Image = Text Entoloma#CRLF#Sinuatum | Face Bahnschrift | Size 40
Image2 = Text Entoloma#CRLF#Sinuatum | LineSpacing 30 | Face Bahnschrift | Size 40 | Offset 400,0
Image3 = Text Entoloma#CRLF#Sinuatum | LineSpacing -30 | Face Bahnschrift | Size 40 | Offset 800,0
```
![LinspacingDemo](https://i.imgur.com/wF8kHAV.png)

## `Offset`
_Default:_ 0,0  
*Parameters:*   
> Offset **OffsetX**, **OffsetY**  

Change text position.  
  
## `Size`
_Default:_ 30  
*Parameter:*   
> Size **Value**  

Text size.  
  
```ini
Image = Text String 1 | Size 80
Image2 = Text String 2 | Size (20*#Scale#) 
```

## `Skew`
_Default:_ 0,0  
_Parameter:_  
>Skew **SkewX**, **SkewY**  

Skew to use in X or Y axis when annotating with text or drawing.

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

## `Style`
_Default:_ Normal  
Choose font style. Valid values:
- `Normal`
- `Italic`
- `Olique`  
  
Eg: `Style Italic`

## `TextKerning`
*Parameter:*   
> TextKerning **Value**    

Text inter-character kerning.  
Example:
```ini
Image  = Text Xeromphalina setulipes | Face Bahnschrift | Size 40
Image2 = Text Xeromphalina setulipes | TextKerning 5 | Face Bahnschrift | Size 40  | Offset 0,100
Image3 = Text Xeromphalina setulipes | TextKerning -5 | Face Bahnschrift | Size 40 | Offset 0,200
```
![TextKerningDemo](https://i.imgur.com/w02XBGx.png)

## `Weight`
_Default:_ 400  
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
 
## `WordSpacing`
*Parameter:*   
> WordSpacing **Value**  

Text inter-word spacing.  
Example:
```ini
Image = Text The Sind sparrow is a passerine bird of the sparrow family Passeridae | Face Bahnschrift | Size 40
Image2 = Text The Sind sparrow is a passerine bird of the sparrow family Passeridae | WordSpacing 20 | Face Bahnschrift | Size 40  | Offset 0,100
Image3 = Text The Sind sparrow is a passerine bird of the sparrow family Passeridae | WordSpacing -20 | Face Bahnschrift | Size 40 | Offset 0,200
```
![WordspacingDemo](https://i.imgur.com/UtQZo1x.png)
