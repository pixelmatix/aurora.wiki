### JSON API Availability ###
The JSON API currently supports sending commands and receiving responses via Serial.

### Commands ###
All input commands available via IR are also available via the API:
```
    { "command":"Update" }
    { "command":"Up" }
    { "command":"Down" }
    { "command":"Left" }
    { "command":"Right" }
    { "command":"Select" }
    { "command":"CycleBrightness" }
    { "command":"PlayMode" }
    { "command":"Palette" }
    { "command":"CycleOverlay" }
    { "command":"ShowClock" }
    { "command":"HideOverlay" }
    { "command":"Power" }
    { "command":"Back" }
    { "command":"BrightnessUp" }
    { "command":"BrightnessDown" }
    { "command":"Menu" }
    { "command":"ShowCurrentMessage" }
    { "command":"AudioScaleUp" }
    { "command":"AudioScaleDown" }
    { "command":"ToggleSettingsMenuVisibility" }
    { "command":"ShowPatternName" }
    { "command":"FreezeDisplay" }

```

### Scrolling Text Messages ###
Scrolling text messages can be shown with the message command:
```
{
  "message": {
    "text": "Serial API is alive!",
    "red": 255,
    "green": 255,
    "blue": 255,
    "top": 20,
    "left": 4,
    "font": "gohufont11b",
    "speed": 28,
    "mode": "bounceReverse"
  }
}
```

### Weather ###
The temperature can be set with the temperature command:
```
{ "temperature":99 }
```

The weather type (animation) can be set with the weatherType command:
```
{ "weatherType":0 }
```

Weather types:

1. sunny
1. cloudy
1. hail
1. lightning
1. partly cloudy
1. partly cloud with rain
1. raining
1. snow
1. snow and rain
1. stormy

### Palette ###
The current palette can be set with the palette command:
```
#!json
{ "palette":"PALETTE NAME" }
```

Available palettes can be listed with the ListPalettes command:
```
#!json
{ "command":"ListPalettes" }
```
The response will contain the palette count and names:
```
#!json
{
  "count": 10,
  "results": [
    "Rainbow",
    "RainbowStripe",
    "Ocean",
    "Cloud",
    "Forest",
    "Party",
    "Grayscale",
    "Heat",
    "Lava",
    "Ice"
  ]
}
```

### Patterns ###
Specific patterns can be shown by name with the pattern command:
```
#!json
{ "pattern":"PATTERN NAME" }
```
Or by index:
```
#!json
{ "pattern":4 }
```

Available patterns can be listed with the ListPatterns command:
```
#!json
{ "command":"ListPatterns" }
```
The response will contain the pattern count and names:
```
#!json
{
  "count": 25,
  "patterns": [
    "FlowField",
    "Spin",
    "Noise",
    "Wave",
    "Attract",
    "Bounce",
    "Flock",
    "Infinity",
    "Plasma",
    "Invaders",
    "Snake",
    "Cube",
    "Fire",
    "Life",
    "Maze",
    "Pulse",
    "RainbowSmoke",
    "Spark",
    "Spiral",
    "Tetrahedron",
    "Ghost",
    "Dots1",
    "Dots2",
    "SlowMandala",
    "Mandala8"
  ]
}
```

### Animations ###
Specific animation files can be shown by name with the pattern command:
```
#!json
{ "animation":"ANIMATION FILE NAME" }
```
Or by index:
```
#!json
{ "animation":4 }
```

Available animation files can be listed with the ListAnimations command:
```
#!json
{ "command":"ListAnimations" }
```
The response will contain the animation file count and names:
```
#!json
{
  "count": 24,
  "animations": [
    "LINES.GIF",
    "PACMAN.GIF",
    "PIXELM~1.GIF",
    "PIXELM~2.GIF",
    "PIXELM~3.GIF",
    "SPIDER~1.GIF",
    "STARQU~1.GIF",
    "TINYFLEX.GIF",
    "TRONLE~1.GIF",
    "BIGBUC~1.GIF",
    "BIGBUC~2.GIF",
    "CHASMD~1.GIF",
    "CHASMD~2.GIF",
    "CHASMD~3.GIF",
    "CHASMD~4.GIF",
    "CHFA72~1.GIF",
    "CH5E87~1.GIF",
    "CH637B~1.GIF",
    "CH2F2A~1.GIF",
    "CH12E0~1.GIF",
    "CHASMM~1.GIF",
    "CHASMM~2.GIF",
    "CHASMM~3.GIF",
    "DROPTURN.GIF"
  ]
}
```

### Brightness ###
Brightness can be set with the brightness command:
```
#!json
{ "brightness":255 }
```

### Background Brightness ###
Background brightness can be set with the backgroundBrightness command:
```
#!json
{ "backgroundBrightness":255 }
```
