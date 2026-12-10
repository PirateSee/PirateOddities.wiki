# PirOdd.SmoothRot

**This object requires your avatar to be set up in a specific way!**
Your avatar structure must look something like this:  
- root (pivot placed at feet)
  - UpperBody (pivot placed at hips)
    - Left Arm
    - Right Arm
    - Head
Note that all of these will have their offset rotation set every frame, including the root bone.

Enables more natural and smooth body and head rotation as the player looks around. Will rotate the root, upper body, head, and arms.
Additionally:
- Body leans with head
- Idle breathing animation
- Full body lean as you look around
- Slight overshoot and spring back

```lua
function PirOdd.SmoothRot.new(bodyRoot)
```

1. bodyRoot [Modelpath]
  The root bone of your model. The model must be set up as follows:

- root (pivot placed at feet)
  - UpperBody (pivot placed at hips)
    - Left Arm
    - Right Arm
    - Head

## Example Usage

```lua
local bodySmoothRot = PirOdd.SmoothRot.new(MODELPATH.root)
```

### Advanced Usage
While the above setup will give you the default functionality, this is a more advanced section for users looking for increased customization or the ability to hook extra functionality to the object.

## Paramaters