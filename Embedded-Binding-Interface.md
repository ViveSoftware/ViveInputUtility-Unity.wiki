# Enable Binding Interface in project
  * Goto [VIU Settings](https://github.com/ViveSoftware/ViveInputUtility-Unity/wiki/VIU-Settings) and check following options
    * VIVE device support (**Required**)
    * Load Binding Config on Start (**Optional**)
    * Enable Binding Interface Switch (**Required**)

![binding_interface_01](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/viu_settings.png)

# Open Binding Interface in running app or editor playing mode
  * By default, you can press **RightShift + B** to open the binding interface
    * Make sure your app gets input focus (by clicking the app preview window or editor scene window)
  * Use your mouse to control the UI shown in the app preview window or editor scene window
    * UI won't shown in VR headset

# Create Bindings
  1. Press '+' icon to add a new binding

![add binding](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/viu_binding_ui_add_binding.png)

  2. Select preferred device

![select device](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/viu_binding_ui_select_device.png)

  3. Select preferred role

![select role](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/viu_binding_ui_select_role.png)

  4. Done!

![select role](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/viu_binding_ui_finish_add.png)

# Save/Load Bindings Config
  * If "Load Binding Config on Start" is enabled, binding interface will automatically load the config (if exists) when app started
  * The config file created by the binding interface is simply written in JSON format
``` JSON
{
    "roles": [
        {
            "type": "HTC.UnityPlugin.Vive.BodyRole",
            "bindings": [
                {
                    "device_sn": "LHR-00DCE3B7",
                    "device_model": 3,
                    "role_name": "RightFoot",
                    "role_value": 4
                }
            ]
        }
    ]
}
```