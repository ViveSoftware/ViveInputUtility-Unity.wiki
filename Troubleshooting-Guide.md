1. No _VIU Settings_ tab appears in Edit > Preferences
   * Check if there is any compile error in Console window
   * If yes, **REMOVE ALL SDKs** imported in current project

1. Errors related to cs files in Assets\HTC.UnityPlugin\VRModule\Modules\
   * Go to File > Build Settings > Player Settings
   * Clear _Scripting Define Symbols_ field
   * Go to Edit > Preferences > VIU Settings
   * Click _Repair Define Symbols_ button

1. VIVE controller shows pattern and no controller input
   * No 100% possible solution yet, please try below methods to resolve
   * [Reported issue](https://github.com/ViveSoftware/ViveInputUtility-Unity/issues/136)
   * Reported occur in Unity Editor, but also occur in actual build?
   * Try restarting SteamVR
   * Try reinstall VIVE drivers

   ![troubleshooting_controller](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/troubleshooting_controller.PNG)

1. Multiple VIVE trackers pairing issue
   * Waiting for developer's response
   * [Reported issue](https://github.com/ViveSoftware/ViveInputUtility-Unity/issues/167)
   * Symptom: Always the last device not shown
   * Unplug BT dongle one by one and check tracker's connection
   * Found the BT dongle that is not paired, change USB port or clear the pairing data and reconnect