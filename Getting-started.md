# Setup Unity Editor

Vive Input Utility for Unity works in Unity Editor (v5.3.6 or newer),
which is available on [Unity Download Page](https://unity3d.com/get-unity/download).
It is recommended to install the latest version to get better VR rendering performance.

# Install plugins

* Open a project in Unity Editor (5.3.6 or newer)
* Import Vive Input Utility plugin from [Unity Asset Store](http://u3d.as/uF7) or download the latest release from [GitHub](https://github.com/ViveSoftware/ViveInputUtility-Unity/releases/latest)
* If your target device is Vive or other OpenVR compatible device, you can also import SteamVR plugin to get better support.
  - SteamVR plugin v2.0.x is currently **not** supported by VIU. Please use [v1.2.3](https://github.com/ValveSoftware/steamvr_unity_plugin/releases/download/1.2.3/SteamVR.Plugin.unitypackage) or older version instead. We are still [working](https://github.com/ViveSoftware/ViveInputUtility-Unity/issues/54) on supporting it.

* If your target device is Oculus, you can also import [OVRPlugin](https://developer.oculus.com/downloads/package/oculus-utilities-for-unity-5/) to get better support.

# Project settings

Go to **Editor > preference > VIUSettings** to open [VIUSettings](https://github.com/ViveSoftware/ViveInputUtility-Unity/wiki/VIU-Settings) window and make sure
your VR device included and checked in the supporting options. Notice that you may need to switch target platform, install 
related plugin or get correct version of Unity Editor to do so.

![VR supported settings](https://github.com/ViveSoftware/ViveInputUtility-Unity/raw/gh-pages/assets/img/viu_settings.png)

# First basic VR scene

After the steps above are done, you can start with creating a basic VR scene.

Just simply replacing the default Main Camera with ViveCameraRig prefab and it's done.

![Adding ViveCameraRig Prefab](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/tutorial_01.png)

This prefab only create device model with tracking, for more advance usage, please reference the example scenes or find more docs on [wiki page](https://github.com/ViveSoftware/ViveInputUtility-Unity/wiki).

# Example Scenes

You can find example scenes at
Assets/HTC.UnityPlugin/ViveInputUtility/Examples

  * [Example 0.Tutorial](Example-0.Tutorial)
  * [Example 1.UGUI](Example-1.UGUI)
  * [Example 2.2DDragDrop](Example-2.2DDragDrop)
  * Example 3.3DDrag
  * [Example 4.Teleport](Example-4.Teleport)
  * [Exmaple 5.ColliderEvent](Example-5.ColliderEvent)
    - Grab objects with controller
  * [Example 6.ControllerManagerSample](Example-6.ControllerManagerSample)
  * Example 7.RoleBindingExmaple