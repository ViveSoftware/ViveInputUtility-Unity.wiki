# Setup Unity Editor

Vive Input Utility for Unity works in Unity Editor (v5.3.6 or newer),
which is available on [Unity Download Page](https://unity3d.com/get-unity/download).
It is recommended to install the latest version to get better VR rendering performance.

# Install plugins

* Open a project in Unity Editor (5.3.6 or newer)
* Import Vive Input Utility plugin from [Unity Asset Store](http://u3d.as/uF7) or download the latest release from [GitHub](https://github.com/ViveSoftware/ViveInputUtility-Unity/releases/latest)
* If your target device is Vive or other OpenVR compatible device, also import SteamVR plugin form [Unity Asset Store](http://u3d.as/content/valve-corporation/steam-vr-plugin)
* If your target device is Oculus, also import OVRPlugin from [Oculus develop website](https://developer.oculus.com/downloads/package/oculus-utilities-for-unity-5/)

# Project settings

Before start editing new scene, make sure the VR supported setting is on.
It can be found in Editor > Preference > Player.

![VR supported settings](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/project_vr_supported_settings.png)

# First basic VR scene

After the steps above are done, you can start with creating a basic VR scene.

Just simply replacing the default Main Camera with ViveCameraRig prefab and it's done.

![Adding ViveCameraRig Prefab](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/tutorial_01.png)

This prefab only create device model with tracking, for more advance usage, please reference the example scenes or find more docs on [wiki page](https://github.com/ViveSoftware/ViveInputUtility-Unity/wiki).