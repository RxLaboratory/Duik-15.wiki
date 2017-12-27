*The box is checked when the feature has already been implemented. This list is not complete yet, it will be updated regularly with the ongoing development of Duik 16.*

# RIGGING

- [x] Better controllers, with controls for display in the effects
- [x] New controller shapes
- [x] New bone shapes
- [x] Bones are more stable (and work with duplicated names)
- [x] IK creation greatly simplified (auto-detection of the controller, the goal, etc.)
- [x] More IK options on the controller, stability improved
- [x] No more "Zero" layer on IK with Shape layers
- [x] The *Morpher* is removed, replaced by the new *Connector* tool

# AUTOMATIONS

- [x] Removed *Path follow* (it's in the geometry options of the AE layers)
- [x] Removed *Lens* (deserves its own script)

## List

- [x] Apply lists on several properties at once
- [x] Animation and expression automatically copied to first slot

## Wiggle

- [x] Link dimensions together to have the same values (very useful with scale properties)
- [x] Better organization of the effect (grouped by axis)
- [x] Add wiggle on several properties at once

## Swing

- [x] The expression has been improved and is faster to compute
- [x] Added an angle control when swing is used with spatial properties
- [x] Added an axis control when swing is used with multi-dimensionnal non-spatial properties (like scale)
- [x]  Add swing on several properties at once

## Wheel

- [x] The radius of the wheel is auto-detected based on layer size
- [x] The computation mode (curved or horizontal movement) can be changed in the effect after the wheel has been created
- [x]  Add wheel on several layers at once

## Spring

- [x] Ability to switch between basic and simulated mode after the creation
- [x] Add spring on several properties at once
- [x] Simulated spring now works on any spatial property

## Blink

- [x] Simplified control
- [x] Works on colors
- [x] Add blink on several properties at once

# ANIMATION 

## Interpolations

- [x] Separated in and out velocities
- [x] Ability to switch in and out interpolations

## Spatial Interpolations

- [x] Ability to set to linear in / bezier out and bezier in / linear out.

## Copy/Paste Animation

- [x] Now works with all properties of the layers, including shapes and styles.
- [x] Option to paste on all layers or only selected layers

# TOOLS

- [x] *Rename* and *Search and Replace*: faster expressions update, performance improvements.