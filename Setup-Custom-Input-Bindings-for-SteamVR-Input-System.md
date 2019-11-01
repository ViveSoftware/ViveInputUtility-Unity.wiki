* __Step 1. Add new action set and actions in SteamVR Input window__
  - After creating custom action set and actions, remember to **Save and generate**

    ![recommended_settings_apply_viu_action_set](https://user-images.githubusercontent.com/2704517/50087566-6b6ad400-023b-11e9-8f92-80858dd355ba.png)

* __Step 2. Bind custom action to controller__
  - Click on **Open Binding UI**(Sometimes the page is blank) or go to SteamVR(top-left corner)>Devices>Controller Settings
  - Bind **myaction** to Trigger

    ![recommended_settings_apply_viu_action_set](https://user-images.githubusercontent.com/2704517/50087566-6b6ad400-023b-11e9-8f92-80858dd355ba.png)

* __Step 3. Create new action script__
  - For SteamVR Plugin v2.0.1, this version is quite buggy
    - **MUST** add _**SteamVR_Behaviour.cs**_ and _**SteamVR_ActivateActionSetOnLoad.cs**_
```
using UnityEngine;
using Valve.VR;

public class MyActionScript : MonoBehaviour
{
    public SteamVR_Action_Boolean myAction;
    public SteamVR_Input_Sources handType;

    void Update()
    {
        Debug.Log("Value GetState:" + myAction.GetState(handType));
        Debug.Log("Value GetStateUp:" + myAction.GetStateUp(handType));
        Debug.Log("Value GetStateDown:" + myAction.GetStateDown(handType));
    }
}
```
  - For SteamVR Plugin v2.1.0 and above
    - **MUST** add _**SteamVR_ActivateActionSetOnLoad.cs**_
