# Introduction

**Reset Pose** is a Blender add-on resets the pose for the currently-selected rig.

# Installation

1. Move the `reset_pose` directory inside Blender's `\scripts\addons\` directory, e.g. `C:\Programs\blender\2.93\scripts\addons\`.
2. Open Blender, then go to `Edit -> Preferences`. The Blender Preferences window will appear.
3. Click the `Add-ons` tab.
4. Search for the words `reset pose` and check the checkbox for `System: Reset Pose`.

![image](https://user-images.githubusercontent.com/11555816/183308779-259b45b7-c33f-47be-b7a7-6ba4b9260c7d.png)

To run this, make a Blender keyboard shortcut and use this for the action: 
* `wm.reset_pose`

If you want to call this add-on manually from Python, use this command:
* `bpy.ops.wm.reset_pose()`

