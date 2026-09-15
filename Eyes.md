# PirOdd.Eyes
Handles eye movement, along with blinking and closing (via provided animations)

Eyes move to point in the same direction that the vanilla head would be looking.

When a blink animation is provided, it plays at random intervals with the rate affected by:
  - Irritation: being in blocks/fluids or the nether
  - Humidity: more humid biomes increase blink rate
  - Dilation: quick changes in light level increase blink rate for a short time

If a closed eye animation is provided, it will play while the player is sleeping, and disable the blink animation while it is playing.

# Simple Usage

Simple eye object, automatically setting up two eyes:
```lua
local eyes = Eyes.new(element, element2, blink, closeEye, left, right, up, down)
```
[Square brackets] shows the data type, (round brackets) show the default value

1. **element [Modelpath]**  
 Left Eye path
2. **element2 [Modelpath] (nil, optional)**  
  Right eye path
3. **blink [Animation] (nil, optional)**  
  Blink Animation, played randomly
4. **closeEye [Animation] (nil, optional)**  
  Close eye animation, typically played while sleeping
5. **left [number] (0.25)**  
  How much the left eye can move left, swapped for the right eye
6. **right [number] (1.25)**  
  How much the left eye can move right, swapped for the right eye
5. **up [number] (0.5)**  
  How much both eyes can move up
5. **down [number] (0.5)**  
  How much both eyes can move down

## Example usage
A simple eye object, auto set up for normal eyes:
```lua
local eyes = PirOdd.Eyes.new(MODELPATH.LeftEye, MODELPATH.RightEye, ANIMPATH.blink, ANIMPATH.closeeyes)
```
Note that the blink and closedeye animations are optional (set nil to ignore)

# Advanced Usage

While the above setup will give you the default functionality, this is a more advanced section for users looking for increased customization or the ability to hook extra functionality to the object.

Snippets here assume you have already set up an eye object:  
`local eyes = PirOdd.Eyes.new(MODELPATH.LeftEye, MODELPATH.RightEye, ANIMPATH.blink, ANIMPATH.closeeyes)`

## Advanced Constructor

Explicitly define many eyes and their limits in a list:

	local eyes = Eyes.newList(elements, blink, closeEye)

1. **elements [table]**
  A list of eye elements and their settings, formatted as such:
```lua
{
	part = MODELPATH,
	left = number or 0.25,
	right = number or 1.25,
	up = number or 0.5,
	down = number or 0.5,
	sides = false,
}
```

2. **blink [Animation] (nil, optional)**  
  Blink Animation, played randomly
3. **closeEye [Animation] (nil, optional)**  
  Close eye animation, typically played while sleeping

## Advanced Example Usage
```lua
	local eyes = PirOdd.Eyes.newList(
		{
			{ -- this is the default for the left eye in the simple call
				part = MODELPATH.LeftEye,
				left = 0.25,
				right = 1.25,
				up = 0.5,
				down = 0.5,
				sides = false,
			},
			{
				part = MODELPATH.CenterEye,
				left = 0.75,
				right = 0.75,
				up = 0.75,
				down = 0.75,
				sides = false, -- set this for eyes on the side of the head
			},
			{ -- this is the default for the right eye in the simple call
				part = MODELPATH.RightEye,
				left = 1.25,
				right = 0.25,
				up = 0.5,
				down = 0.5,
				sides = false,
			},
		}, ANIMPATH.blink, ANIMPATH.closeeyes)
```
The list of elements can be as long as needed

## Parameters:
Listed below are customization fields within the returned table that can be set to change the behavior of the object.  
The snippet shows the default value of the field

### closeEye

`eyes.closeEye = ANIMPATH.closeeyes`  
Animation to play when eyes are closed, typically when sleeping
### fastBlinkChance

`eyes.fastBlinkChance = 0.15` 
% chance (0-1) for a second blink to occur immediately after a previous one
### forceClose

`eyes.forceClose = false`  
When true, forces the closeEye animation to play and disables blinking
### disableBlink

`eyes.disableBlink = false`  
Set true to disable the random blink
### eyeShakeMulti

`eyes.eyeShakeMulti = 1`  
How much eyes will shake from irritation
### fearShakeFactor

`eyes.fearShakeFactor = 1`  
How much eyes will shake from fear (damage)
### fearScaleFactor

`eyes.fearScaleFactor = 0.3`  
Smallest multipler eyes will shrink from fear (damage)
### dilationAdjustmentSpeed

`eyes.dilationAdjustmentSpeed = 1`  
Multiplier to how fast eyes will adjust to new light levels
### dilationBlinkEffect

`eyes.dilationBlinkEffect = 1`  
Multiplier for light level changes accelerating blinking
### humidityBlinkEffect

`eyes.humidityBlinkEffect = 1`  
Multiplier for biome humidity accelerating blinking
### irritantBlinkEffect

`eyes.irritantBlinkEffect = 1`  
Multiplier for irritants accelerating blinking
### dilationScale

`eyes.dilationScale = 0.2`  
Multipler for how big eyes get at darkest dilation

## Ticking variables
These values update every tick and can be referenced by external scripts to monitor the state of the object.

### irritated

`bool = eyes.irritated`  
True when in a block/liquid, or in the nether
### dilation

`number = eyes.dilation`  
Currently adjusted light, 1 is light level 15, and 0 is 0, slowly approaches the current observed light level based on dilationAdjustmentSpeed
### oldHeadRot

`Vector3 = eyes.oldHeadRot`  
Head rotation from last tick

## Functions

```lua
eyes:ForceBlink()
```  
Forces a blink animation