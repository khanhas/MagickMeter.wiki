# _Parameter:_ **String**
  Add **String** to current 
```ini
Image = Text I am A String
```

# Modifers:  
## `Canvas` *Default:* 600,600  
Define text region. Any pixel exceed this region is cutoff.  

```ini
Image = Text Example String 1 | Canvas 800,400`  
Image2 = Text Example String 2 | Canvas #CurrentConfigWidth#,([HeaderHeight] * 2)
```  
    
## `Anchor` *Default:* LeftTop
  Unlike Rainmeter String meter, defining anchor of text changes both text *alignment* and *original position* to 
- `LeftTop` (or `Left`),  
- `LeftCenter`,  
- `LeftBottom`,  
- `RightTop` (or `Right`),  
- `RightCenter`,  
- `RightBottom`,  
- `CenterTop` (or `Center`),  
- `CenterCenter`,  
- `CenterBottom`  
of **canvas**.
  
Example:  
```ini
Image = D:\kannaWow.png | Canvas 400,400
Image2 = Text One | Extend TextStyle   | Anchor Left
Image3 = Text Two | Extend TextStyle   | Anchor LeftCenter
Image4 = Text Three | Extend TextStyle | Anchor LeftBottom
Image5 = Text Four | Extend TextStyle  | Anchor Center
Image6 = Text Five | Extend TextStyle  | Anchor CenterCenter
Image7 = Text Six | Extend TextStyle   | Anchor CenterBottom
Image8 = Text Seven | Extend TextStyle | Anchor Right
Image9 = Text Eight | Extend TextStyle | Anchor RightCenter
Image10 = Text Nine | Extend TextStyle | Anchor RightBottom
TextStyle = Canvas 400,400 | Size 32 | Face Segoe UI | Weight 700 | Color hsl(0,70,60)
```

![TextAnchorExample](https://i.imgur.com/wImG83Z.png)

## `Face` *Default:* Arial
Use a font for your string. It can be:
- Installed font family name. 
```ini
Image = Text Me Me | Face Comic Sans Ms | ...
```
- Font file in YourSkinFolder\\@Resources\Fonts folder. 
```ini
Image = Text Big | Face @Avantgarde.ttf | ...
```
- Direct link to font file. Not recommend for publishing skin.
```ini
Image = Text Boy | Face F:\FontCollection\Elegant Lux Mager.otf | ... 
```

## `Size` *Default:* 30
Text size.  
  
```ini
Image = Text String 1 | Size 80
Image2 = Text String 2 | Size (20*#Scale#) 
```

## `Color` *Default:* 0,0,0,255
Text color. Check out !(Color)[color formats].
  
`Color 180,0,50`  
`Color 65,255,30,(255 * #Time# / 60)`  
`Color 5050ff`  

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

## `Stretch` *Default:* 1
Choose font stretch, only available for installed fonts. Valid values:
- `1` - Normal Stretch
- `2` - Ultra Condensed Stretch
- `3` - Extra Condensed Stretch
- `4` - Condensed Stretch
- `5` - Semi Condensed Stretch
- `6` - Semi Expanded Stretch
- `7` - Expanded Stretch
- `8` - Extra Expanded Stretch
- `9` - Ultra Expanded Stretch  

Eg: `Stretch 4`
  
## `Style` *Default:* Normal
Choose font style. Valid values:
- `Normal`
- `Italic`
- `Olique`  
  
Eg: `Style Italic`

## `AntiAlias` *Default:* 1
Set to `0` to turn off edge smoothing.