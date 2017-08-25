This example shows how to build up the basic environment that can interact with Unity built-in UI component.

* After opening a new scene, remove default Main Camera and drag the ViveCameraRig prefab to setup a basic VR scene. This prefab simply include VR devices like HMD(Camera), controllers and trackers.

![tutorial_01](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/tutorial_01.png)

***
* Add VivePointers prefab into the scene. This prefab contains 2 event raycasters that can interact with the UI elements.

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