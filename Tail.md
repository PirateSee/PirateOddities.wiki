# PirOdd.Tail
Creates a tail object for the specified modelpath:
```lua
local tail = PirOdd.Tail.new(tailPath, xlimit, ylimit)
```

[Square brackets] shows the data type, (round brackets) show the default value

1. **tailPath [Modelpath]**  
 Tail modelpath, either a list of tail elements or the root element (see examples)
2. **xLimit [number] (45)**  
  maximum pitch rotation per segment
2. **yLimit [number] (45)**  
  maximum yaw rotation per segment

## Example Usage
A simple call using a table of segments
```lua
	local tailPaths = {
		MODELPATH.Tail1,
		MODELPATH.Tail1.Tail2,
		MODELPATH.Tail1.Tail2.Tail3,
		MODELPATH.Tail1.Tail2.Tail3.Tail4,
		-- etc ...
	}

	local tail = PirOdd.Tail.new(tailPaths)
	-- configure physics
	-- default values for dampening, stiffness, mass
	tail:setBounceValues(0.4,0.1,2)
```

A call using automatic segment finding

```lua
	local tail = PirOdd.Tail.new(MODELPATH.Tail1)
```
For the above to work, the tail must be arranged like this in blockbench:
* Tail1
  * Tail2
    * Tail3
      * [etc, in ascending order]

The root name (etc `Tail`) can be any name, as long as all segments have the same root  
Optionally the root could be named without a number: `Tail` and the rest `Tail2` and up

# Advanced Usage

While the above setup will give you the default functionality, this is a more advanced section for users looking for increased customization or the ability to hook extra functionality to the object.

Snippets here assume you have already set up an eye object and saved the object to a variable:  
```lua
local tail = PirOdd.Tail.new(MODELPATH.Tail1)
```

## Parameters:
Listed below are customization fields within the returned table that can be set to change the behavior of the object.  
The snippet shows the default value of the field

### idleXPeriod

`tail.idleXPeriod = 60`  
How many ticks for the horizontal tail sway to repeat
### idleXIntensity

`tail.idleXIntensity = 15`  
How many degrees to sway horizontally
### idleYPeriod

`tail.idleYPeriod = 40`  
How many ticks for the vertical tail sway to repeat
### idleYIntensity

`tail.idleYIntensity = 15`  
How many degrees to sway vertically
### velIntensity

`tail.velIntensity = 1`  
How much the tail is affected by velocity
### bodyYawIntensity

`tail.bodyYawIntensity = 1`  
How much the tail is affected by rotating in place
### offset

`tail.offset = 0`  
Offset idle sway by this many ticks (useful for desyncing multiple tails)
### segmentOffset

`tail.segmentOffset = 0`  
Offset idle sway by this many ticks for each segment down
### segmentDecay

`tail.segmentDecay = 0`  
Multiply tail segment movement intensity by 1/segmentDecay each segment down  
Values less than 1 will amplify tail movement instead
### tailSpeedMulti

`tail.tailSpeedMulti = 0`  
Multiplier of tail idle speed
## Ticking variables
These values update every tick and can be referenced by external scripts to monitor the state of the object.

### tailTime

`number = eyes.tailTime`  
Current time of idle animation, increases by tailSpeedMulti every tick