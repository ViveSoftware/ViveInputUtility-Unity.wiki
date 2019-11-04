* __Step 1. Add new action set and actions in SteamVR Input window__
  - After creating custom action set and actions, remember to **Save and generate**

    ![custombinding1](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/custombinding1.png)

* __Step 2. Bind custom action to controller__
  - Click on **Open Binding UI**(Sometimes the page is blank) or go to SteamVR(top-left corner)>Devices>Controller Settings
  - Bind **myaction** to Trigger

    ![custombinding2](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/custombinding2.png)
    ![custombinding3](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/custombinding3.png)
    ![custombinding4](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/custombinding4.png)

* __Step 3. (METHOD 1) Create new action script__
  - For SteamVR Plugin v2.0.1, this version is quite buggy
    - **MUST** add _**SteamVR_Behaviour.cs**_ and _**SteamVR_ActivateActionSetOnLoad.cs**_
    ![custombinding5](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/custombinding5.png)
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
* __Step 3. (METHOD 2) Create new action script__
  - For SteamVR Plugin v2.1.0 and above
    - **MUST** add _**SteamVR_ActivateActionSetOnLoad.cs**_
    ![custombinding6](https://github.com/ViveSoftware/ViveInputUtility-Unity/blob/gh-pages/assets/img/custombinding6.png)
```
using UnityEngine;
using Valve.VR;

public class MyActionScript : MonoBehaviour
{
    public SteamVR_Action_Boolean myAction;
    public SteamVR_Input_Sources handType;

    void Start()
    {
        myAction.AddOnStateDownListener(TriggerDown, handType);
        myAction.AddOnStateUpListener(TriggerUp, handType);
    }

    public void TriggerUp(SteamVR_Action_Boolean fromAction, SteamVR_Input_Sources fromSource)
    {
        //TODO
    }

    public void TriggerDown(SteamVR_Action_Boolean fromAction, SteamVR_Input_Sources fromSource)
    {
        //TODO
    }

    void Update()
    {
        Debug.Log("Value GetState:" + myAction.GetState(handType));
        Debug.Log("Value GetStateUp:" + myAction.GetStateUp(handType));
        Debug.Log("Value GetStateDown:" + myAction.GetStateDown(handType));
    }
}
```