This example will guide you how to customize controller tooltips to fit your needs.

* Steps to config your project

![image](https://github.com/ViveSoftware/ViveInputUtility-Unity/assets/33050705/bc9d94a3-1a26-4765-bd2f-f73d88a9163a)
1. Checked Simulator under Edit>Preference...>VIU Settings
2. Change Device Index 1 and 2 to Vive Focus 3 Controller
3. Change Override Model to Vive Focus 3 Controller for both RightModel and LeftModel

![image](https://github.com/ViveSoftware/ViveInputUtility-Unity/assets/33050705/a2c6df53-b4a6-4710-8d40-9627880a5f14)

4. Under Tooltip>TooltipRenderer, set Vive Focus 3 Controller to corresponding tooltip rig asset

![image](https://github.com/ViveSoftware/ViveInputUtility-Unity/assets/33050705/5af18640-d6ad-4fb4-b809-b2ac34c70134)

5. In Play mode, you can see Teleport and Open Menu labels on right controller

![image](https://github.com/ViveSoftware/ViveInputUtility-Unity/assets/33050705/260ea52e-e76e-4e23-8c13-ec77b795deb1)

* Modify ModeManager.cs to meet your needs. By default, it is set to Right controller
* How to adjust tooltip rig asset

1. By default, it is set to Raw mode(PoseMode) for Vive Focus 3 controller

![image](https://github.com/ViveSoftware/ViveInputUtility-Unity/assets/33050705/3cbbcf12-fc25-4e33-8ab4-c34a81c2d7f3)

2. Modify Button Position/Normal, drag your transform to yellow box
3. Modify Label Position/Normal/Up, drag your transform to blue box






