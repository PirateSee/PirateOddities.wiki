# PirOdd.Ears

Adds moving ears that follow head movement. They have a random flick animation.
By default, they assume top-mounted ears (eg. cat ears) but can be configured for side-mounted ears (eg. elf ears)

```lua
Ears.new(elementLeft,elementRight, min, max)
```

[Square brackets] shows the data type, (round brackets) show the default value

1. **elementLeft [Modelpath]**  
 Left Ear path
1. **elementRight [Modelpath]**  
 Right Ear path
1. **min [Vector3] (-80,-40,-45)**  
 Minimum possible ear angle
1. **max [Vector3] (80,40,45)**  
 Maximum possible ear angle

## Example usage
A simple eye object, auto set up for normal eyes:
```lua
local ears = PirOdd.Ears.new(MODELPATH.LeftEar, MODELPATH.RightEar)
```

Configuration for elf (side/horiztonal) ears
```lua
local ears = PirOdd.Ears.new(MODELPATH.LeftEar, MODELPATH.RightEar)
-- stop flicking and switch to side (elf) ears
ears.flickChance = -1
ears.horizontal = true
```

# Advanced Usage

While the above setup will give you the default functionality, this is a more advanced section for users looking for increased customization or the ability to hook extra functionality to the object.

Snippets here assume you have already set up an eye object and saved the object to a variable:  
```lua
local ears = PirOdd.Ears.new(MODELPATH.LeftEar, MODELPATH.RightEar)
```

## Paramaters

### velIntensity

`tail.velIntensity = 1`  
How much the ears are affected by velocity
### flickIntensity

`tail.flickIntensity = 1`  
How much force the random ear flick animation has
### flickChance

`tail.flickChance = 200`  
The odds (1/flickChance) of a ear flick occurring every tick. Set to -1 to disable flicking
### minYaw

`tail.minYaw = -20`  
Minimum yaw caused by head turning
### maxYaw

`tail.maxYaw = 20`  
Minimum yaw caused by head turning
### minYaw

`tail.minPitch = -40`  
Minimum pitch caused by head turning
### maxYaw

`tail.maxPitch = 40`  
Minimum pitch caused by head turning
### horizontal

`tail.horizontal = false`  
Changes various forces to cause the most movement on the y/z axis instead of x/z (good for elf ears)