### Development Environment Setup
1. Unity 2017.4 with Android Support
   * Note: GoogleVR SDK recommends Unity 2017.4 or newer
1. Android SDK (version 3859397)
   * sdkmanager --sdk_root=<android_sdk_home> --package_file=<[pkg_file](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/doc/pkg_files.txt)>
1. Java JDK (jdk1.8.0_171)
   * Note: Java JDK **10** is not compatible

***
### Steps to build APK
1. Download and import Vive Input Utility([GitHub](https://github.com/ViveSoftware/ViveInputUtility-Unity/releases), [Asset Store](http://u3d.as/uF7)).

   ![portingguide_01](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/portingguide_01.png)

1. Download and import [GoogleVR SDK](https://github.com/googlevr/gvr-unity-sdk/releases) Unity plugin
   * Go to Assets > Import Package > Custom Package… and select GoogleVRForUnity_*.unitypackage

1. Go to **Edit > Preferences… > VIU Settings**, click Switch Platform button of Daydream

   ![portingguide_03](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/portingguide_03.png)

1. Import recommended WaveVR Settings

   ![portingguide_04](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/portingguide_04.png)

1. Check VIVE Focus in VIU Settings

   ![portingguide_08](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/portingguide_08.png)

1. Add ViveCameraRig and VivePointers prefabs to your scene, refer to [Example 0.Tutorial](Example-0.Tutorial)

   ![portingguide_09](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/portingguide_09.png)

***
### Troubleshooting
1. Unity Editor did not install Android Support

   ![portingguide_05](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/portingguide_05.png)

   ![portingguide_06](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/portingguide_06.png)

1. Setup External Tools in Unity Preferences

   ![portingguide_07](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/portingguide_07.png)

***
