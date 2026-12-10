Welcome to the PirateOddities wiki!

Things are still being set up here, please be patient...

See the list of objects on the right

## How to use this libary

Object constructors use a minimum amount of parameters to set up, the rest can be changed by refrencing the table returned by the constructor.

As an example:
```lua
local ears = PirOdd.Ears.new(MODELPATH.root.UpperBody.Head.LeftEar, MODELPATH.root.UpperBody.Head.RightEar)
```
This only accepts the ear paths, if you want to change the settings you edit the table's values:

```lua
-- stop flicking
ears.flickChance = -1
-- ears are small and on the side, so reducing effects
ears.velIntensity = 0.3
ears.horizontal = true
-- reduce how much ears move with head
ears.minYaw = -10
ears.maxYaw = 10

ears.minPitch = -15
ears.maxPitch = 15
```
Sometimes functions are provided to change related values or to be used during runtime:
```lua
-- disable ears
ears:setEnabled(false)
```
Refer to each object's documentation for which values should be changed via function (as a general rule, if you want to change values specified in the constructor it usually has a special function, otherwise edit the table directly)

The objects in this library typically are very specialized towards their purpose, and may do multiple related things together (eg. eyes, blinking, and eye dilation all in one), however more general versions may exist.
