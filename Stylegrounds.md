# Cloudscape Dynamic

A ported alternate version from Communal Helper, based on the basic CommunalHelper's Cloudscape features, the following field is now dynamic and can be set as instead of a number, but a slider or counter name, or a math expression based on slider name:

**Inner Radius, Outer Radius, **

**Offset X, Offset Y, **

**Delta Offset X, Delta Offset Y, **

**Parallax X, Parallax Y, **

**Inner Rotation, **

**Outer Rotation, **

**Alpha**

And all the colors in this styleground, **supports alpha adjustments**, the original **Alpha** field became the overall alpha multiplier in this version

*Currently only the most basic feature has been ported and only part of the fields are dynamic-supported, and this effect is still experimental for now, but if the feedback is not that bad, more extensions would be made in the future*

# Custom Rain

Customizable rain effect

# Wind Rain

Customizable Rain effect that will be affected when the map contains certain wind pattern

# Water Surface

Inspired by Dream Overdose from Esoterica Contest, now we introduce a particle styleground that's designed to imitate live water surface and making the particles scroll differently from near-side to far-side

# Modified Animated Parallax

So, I'm sure most of you have used Maddie's Animated Parallax in your map, or at least you have heard of it in some way, so after discussing with Maddie, I made an alternate version with more interesting customizations, which I'll introduce below

## Setup

Generally, if you wanna use features from **Maddie's Helping Hand**, you need to place your file in **bgs/MaxHelpingHand/animatedParallax** folder.
But to use ChroniaHelper's Modified Animated Parallax, the files must be placed in **bgs/ChroniaHelper/modifiedParallax** folder instead, so that it works separatedly from Maddie's for feature sandboxing concerns.

After putting your styleground files in the correct folder, now create a `.meta.yaml` file that has the same name as your styleground file, for example:
I placed a series of animations like **bg00.png, bg01.png, bg02.png ...** here in **bgs/ChroniaHelper/modifiedParallax/UnderDragon/DragonMap** folder
Then the file name is, without number suffix, **bg**.
So I need to create a new file named **bg.meta.yaml** just beside the animations:
bgs/ChroniaHelper/modifiedParallax/UnderDragon/DragonMap/bg.meta.yaml

And we're set!

After placing the files correctly, now we'll introduce the features, which is the things to write into that meta file

## meta.yaml features

### FPS

Defines how fast the animation should play

Format: `FPS: integer`

```YAML
FPS: 12
```

### Frames

This may require some basic knowledge of XML format, cause this format is exactly the same as XML `frames` parameter
Which defines how the animation should be played

Format: `Frames: animation sequence`

```YAML
Frames: 0-2,3*6,5,3,2,0
```

### Trigger Flag

If this parameter is included, the styleground will no longer play automatically when placed, instead it only plays when certain flag is active

Format: `TriggerFlag: flag name`

```YAML
TriggerFlag: playFlag
```

### Reset Flag

ResetFlag, once the flag is triggered, the parallax will immediately reset to the Reset Frame, if not set, the default Reset Frame is 0

Format: `ResetFlag: flag name`

```YAML
ResetFlag: resetFlag
```

### Reset Frame

ResetFrame, the frame index that the parallax should reset to, by default 0

Format: `ResetFrame: integer`

```YAML
ResetFrame: 0
```

### Play Once

PlayOnce, whether the parallax should stop playing after the parallax reached the last frame of the animation

Format: `PlayOnce: bool`

```YAML
PlayOnce: true
```

### Speed Slider

SpeedSlider, using a slider in-game to control the parallax play speed, unlike the `FPS` one above, this one is doesn't change the basis play speed of the animation, this one is more for in-game tweaks
Note that the SpeedSlider is a modification value **based on 1**, for example, if the speedSlider has a value of 0.5, then the animation speed would be 0.5 + 1 == 1.5

Format: `SpeedSlider: slider name`

```YAML
SpeedSlider: bgSpeed
```

### Alpha Expression

AlphaExpression, an expression built-in ChroniaHelper that uses sliders and flags to calculate mathmetical results

Format: `AlphaExpression: ChroniaHelper Math Expression`

```YAML
AlphaExpression: 1-bgAlpha
```

### Frame Index Flag

FrameIndexFlag, enables specific flags when the animation reached certain frame index from its total frames

Note that this index is an absolute value, counting the processed animation frame order, which means the "Frames" setting above will affect this setting, so if you set up an animation like "0*30, 1-4, 7", there'll be 35 frames in total, and the original "xxx01.png" would be the 31st frame, equals to index 30

Format: `FrameIndexFlag: a list of expressions`

```YAML
FrameIndexFlag:
  - 0, 1, 2; FirstFlag
  - 3, 4, 5; SecondFlag, ThirdFlag
```

### Texture Index Flag

TextureIndexFlag, enables specific flags when the animation is using the certain index of the textures

Note that this value only cares about which frame of the textures you're using, so even if you set up an animation like "0*30, 1-4, 7", the original "xxx01.png" will still be indexed as 1 in here

Format: `TextureIndexFlag: a list of expressions`

```YAML
TextureIndexFlag:
  - 0, 1, 2; FirstFlagAlt
  - 3, 4, 5; SecondFlagAlt, ThirdFlagAlt
```

### Override Frame Counter

OverrideFrameCounter, if the content is not empty, the frame of the parallax will be forced to that specific frame which equals to the value of the setup counter

Format: `OverrideFrameCounter: counter name`

*WARNING: USE THIS WITH CAUTION*

```YAML
OverrideFrameCounter: overrideCounterA
```

### Override Texture Counter

OverrideTextureCounter, if the content is not empty, the frame of the parallax will be forced to that specific frame which uses the texture index that equals to the value of the setup counter

Format: `OverrideTextureCounter: counter name`

*WARNING: USE THIS WITH CAUTION*

```YAML
OverrideTextureCounter: overrideCounterB
```

### Override Position

OverridePosition, override position with a slider value

Format: 
```
OverridePositionX: slider name
OverridePositionY: slider name
```

*WARNING: USE THIS WITH CAUTION*

```YAML
OverridePositionX: overrideSliderA
OverridePositionY: overrideSliderB
```

### Override Speed

OverrideSpeed, override speed with a slider value

Format:
```
OverrideSpeedX: slider name
OverrideSpeedY: slider name
```

*WARNING: USE THIS WITH CAUTION*

```YAML
OverrideSpeedX: overrideSliderC
OverrideSpeedY: overrideSliderD
```

### Delta Position

Delta Position, unlike force replacing the position value above, this only gives an offset to the styleground based off its original real-time value

Format:
```
DeltaPositionX: slider name
DeltaPositionY: slider name
```

*WARNING: USE THIS WITH CAUTION*

```YAML
DeltaPositionX: deltaX
DeltaPositionY: deltaY
```

### Override Scroll

OverrideScrollX, OverrideScrollY, replacing the original scroll value

Format:
```
OverrideScrollX: slider name
OverrideScrollY: slider name
```

*WARNING: USE THIS WITH CAUTION*

```YAML
OverrideScrollX: scrollX
OverrideScrollY: scrollY
```

### Override Scale

OverrideScale, replacing the original parallax scale fix

Format: `OverrideScale: a slider name or a value`

*WARNING: USE THIS WITH CAUTION*

```YAML
OverrideScale: bgScale
```

### Override Rotation Origin X/Y

Override the origin point of the spinning of the parallax

*WARNING: USE THIS WITH CAUTION*

Format: 
```
OverrideRotationOriginX: a slider name or a value
OverrideRotationOriginY: a slider name or a value
```

### Override Rotation

Overriding the rotation of a certain parallax

*WARNING: USE THIS WITH CAUTION*

Format:
```
OverrideRotation: a slider name or a value (value as degree)
```

### Override Rotation Speed

Overriding the rotation speed of a certain parallax

*WARNING: USE THIS WITH CAUTION*

Format:
```
OverrideRotationSpeed: a slider name or a value
```

## Finishing Up

If your meta.yaml file is written correctly, it should be looking like something like this:

```YAML
FPS: 12
TriggerFlag: playFlag
PlayOnce: true
TextureIndexFlag:
  - 0, 1, 2; FirstFlagAlt
  - 3, 4, 5; SecondFlagAlt, ThirdFlagAlt
OverrideTextureCounter: overrideCounterB
...
```