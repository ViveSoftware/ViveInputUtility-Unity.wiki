# Installation

* Open a project in Unity Editor (5.3.6 or newer)
* Import Vive Input Utility plugin from [Unity Asset Store](http://u3d.as/uF7) or download the latest release from [GitHub](https://github.com/ViveSoftware/ViveInputUtility-Unity/releases/latest)
* If your target device is Vive or other OpenVR compatible device, also import SteamVR plugin form [Unity Asset Store](http://u3d.as/content/valve-corporation/steam-vr-plugin)
* If your target device is Oculus, also import OVRPlugin from [Oculus develop website](https://developer.oculus.com/downloads/package/oculus-utilities-for-unity-5/)

# Creating First Scene

* Remove default Main Camera and add the [CameraRig] prefab to setup a basic VR supported scene.

![tutorial_01](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/tutorial_01.png)

***
* Add VivePointers prefab into the scene.

![tutorial_02](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/tutorial_02.png)

***
* Create an UI button in hierarchy.

![tutorial_03](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/tutorial_03.png)

***
* Remove default event system object (Optional).
* Select default canvas object.
* Remove canvas scalar component (Optional).
* Remove graphic raycaster component (Optional).
* Set render mode to "World Space".

![tutorial_04](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/tutorial_04.png)

***
* Click "Add Component" to add the CanvasRaycastTarget script.

![tutorial_05](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/tutorial_05.png)

***
* Set rect transform on canvas and button to locate them into your VR camera's sight.

![tutorial_06](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/tutorial_06.png)
![tutorial_07](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/tutorial_07.png)

***
* UGUI now catches events from your Vive controllers!
* You can find this tutorial scene in Asset/HTC.UnityPlugin/ViveInputUtility/Examples/0.Tutorial

![tutorial_08](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/tutorial_08.png)
