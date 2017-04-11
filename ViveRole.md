ViveRole is a mapping system that relate between logic roles to OpenVR device indices.
Each role has their own auto-mapping logic, and binding API allow user to customize the relation.
Noting that:
* Both mapping (role \<=\> device index) binding (role \<=\> device serial number) are one-on-one relation
* When a device serial number is binding to a role, it means that role is always mapping to the specific device
* If the bound device is disconnected, the bound role will not mapping to any device index (returns invalid index).

Currently there are 4 built-in roles:
* **DeviceRole**
    - role that mapping to all 16 devices, ordered exactly same as device index.
* **HandRole**
    - role related to standard Vive controllers, with basic RightHand/LeftHand recognition.
* **TrackerRole**
    - role related to Vive trackers, first conntected tracker will be mapping to Tracker1.
* **BodyRole**
    - role related to devices that tracking human limbs.

You can create custom role in an instant by adding **ViveRoleEnumAttribute** to your enum type.
For example:
``` csharp
using HTC.UnityPlugin.Vive;

[ViveRoleEnum((int)MyEquipRole.None)]// must indicate a initial/null state as a invalid role
public enum MyEquipRole
{
    None,
    MainWeapon,
    SecondaryWeapon,
    Shield,
    ...
}
```

You can customize auto-mapping logic by implementing **ViveRoleHandler\<EnumType\>** and call **ViveRole.AssignMapHandler()** to enable it.
For Example:
``` csharp
using UnityEngine;
using HTC.UnityPlugin.Vive;

public class MyEquipRoleHandler : ViveRole.MapHandler<MyEquipRole>
{
    // called when handler is assigned
    public override void OnInitialize() { RemapAll(); }
    // called when device connected or disconnected
    public override void OnConnectedDeviceChanged(uint deviceIndex, ETrackedDeviceClass deviceClass, string deviceSN, bool connected) { RemapAll(); }
    // called when binding changed (Ex. when ViveRole.GetMap<MyEquipRole>().BindRole called)
    public override void OnBindingChanged(MyEquipRole role, string deviceSN, bool bound) { RemapAll(); }
    // called when OpenVR TrackedDeviceRoleChanged event emitted
    public override void OnTrackedDeviceRoleChanged() { RemapAll(); }

    public void RemapAll()
    {
        // some auto mapping algorithm...
        // call protected function here to map/unmap relations
        // this.UnmappingAll() to unmap all relations
        // this.MappingRole(MyEquipRole role, uint deviceIndex) to map the role to the device
    }
}

public class MyEquipRoleManager : MonoBehaviour
{
    public readonly MyEquipRoleHandler handler = new MyEquipRoleHandler();

    public void Awake()
    {
        // must assign the handler to enable auto-mapping
        ViveRole.AssignMapHandler(handler);
    }

    public bool TryGetEquipPosition(MyEquipRole role, out Vector3 pos)
    {
        pos = VivePose.GetPoseEx(role).pos;
        return VivePose.IsValidEx(role);
    }
}
```