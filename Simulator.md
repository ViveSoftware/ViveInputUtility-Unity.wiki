* Simulator is a fake VRModule that spawn/remove fake devices, create fake tracking and fake input events.
* Requires checking the Simulator support toggle in **Edit > Preferences... > VIUSettings**.
* Simulator can only be enabled when no VR device detected.

* There are 2 ways to manipulate the fake devices
1. Handle events by script manually
   1. HTC.UnityPlugin.VRModuleManagement.VRModule.Simulator.onUpdateDeviceState
      1. Invoked each frame when VRModule performs a device state update
      1. Write device state into currState argument to manipulate devices
      1. Read-only argument prefState preserved device state in last frame
1. Use Keyboard-Mouse control (can be disabled in VIUSettings)
   1. Add/Remove/Select devices
      1. [0~9] Add and select device N if device N is not selected, otherwise, deselect it
      1. [` + 0~5] Add and select device 10+N if device 10+N is not selected, otherwise, deselect it
      1. [Shift + 0~9] Remove and deselect device N
      1. [Shift + ` + 0~5] Remove and deselect device 10+N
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
      1. [Hold Shift + MouseMove] Touch Trackpad on selected device
   1. Control HMD
      1. [T] Move hmd forward
      1. [G] Move hmd backward
      1. [H] Move hmd right
      1. [F] Move hmd left
      1. [Y] Move hmd up
      1. [R] Move hmd down
      1. [N] Roll+ hmd
      1. [V] Roll- hmd
      1. [B] Reset hmd roll
      1. [I] Pitch+ hmd
      1. [K] Pitch- hmd
      1. [L] Yaw+ hmd
      1. [J] Yaw- hmd
* Note: When the simulator is enabled, it is always started with 3 fake devices
1. [0] HMD (selected)
1. [1] Right Controller
1. [2] Left Controller