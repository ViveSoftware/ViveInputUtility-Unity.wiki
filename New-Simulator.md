* Simulator is a mock VRModule that spawns and removes simulated devices which simulate tracking and input events.
* Simulator allows developers to test scenes using mouse and keyboard without the need for VR devices.
* Requires checking the Simulator support toggle in **Edit > Preferences... > [VIU Settings](VIU-Settings)**.
* Simulator can only be enabled when no VR device is detected.

***
* There are 2 ways to manipulate the simulated devices
1. Handle events by script manually
   1. HTC.UnityPlugin.VRModuleManagement.VRModule.Simulator.onUpdateDeviceState
      1. Invoked each frame when VRModule performs a device state update
      1. Write device state into currState argument to manipulate devices
      1. Read-only argument prefState preserved device state in last frame

1. Use Keyboard-Mouse control (can be disabled in VIU Settings)
   1. Add/Remove/Select devices
      1. [0~9] Add and select device N if device N is not selected
      1. [` + 0~5] Add and select device 10+N if device 10+N is not selected
      1. [Shift + 0~9] Remove and deselect device N
      1. [Shift + ` + 0~5] Remove and deselect device 10+N
      1. [ESC] When a device is selected, deselect it
   1. Control selected device
      1. [W] Move selected device forward
      1. [S] Move selected device backward
      1. [D] Move selected device right
      1. [A] Move selected device left
      1. [E] Move selected device up
      1. [Q] Move selected device down
      1. [C] Roll+ selected device
      1. [Z] Roll- selected device
      1. [X ] Reset selected device roll
      1. [ArrowUp] Pitch+ selected device
      1. [ArrowDown] Pitch- selected device
      1. [ArrowRight] Yaw+ selected device
      1. [ArrowLeft] Yaw- selected device
      1. [MouseMove] Pitch/Yaw selected device
      1. [MouseLeft] Press Trigger on selected device
      1. [MouseRight] Press Trackpad on selected device
      1. [MouseMiddle] Press Grip on selected device
      1. [M] Press Menu button on selected device
      1. [Hold Shift + MouseMove] Touch Trackpad on selected device
   1. Control HMD
      1. [T] Move forward
      1. [G] Move backward
      1. [H] Move right
      1. [F] Move left
      1. [Y] Move up
      1. [R] Move down
      1. [N] Roll+
      1. [V] Roll-
      1. [B] Reset roll
      1. [I] Pitch+
      1. [K] Pitch-
      1. [L] Yaw+
      1. [J] Yaw-
   1. Others
      1. [ESC] When no device is selected, pause Simulator
      1. [F1] Toggle instructions
      1. [F2] Align devices with HMD
      1. [F3] Reset all devices to initial state

***
* When no simulated device is selected, use **WASD / QE** keys and **Mouse** to control all connected devices as a group
* Device index color indicates the device status. White: connected / Green: selected / Grey: not connected
* When Simulator is enabled, it is always started with 3 simulated devices
1. [0] HMD 
1. [1] Right Controller
1. [2] Left Controller