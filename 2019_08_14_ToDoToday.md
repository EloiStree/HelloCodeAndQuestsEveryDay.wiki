# To do today
_Le 14: Create your first hello world in Oculus Quest (under Android)_

[Where to start ->](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/93)   
[Oculus Light](https://gitlab.com/eloistree/2019_07_23_OculusQuestLight/blob/master/OculusIntegrationLight.unitypackage)  
- [x] Installer Java et Android
- [x] Set [phone as developer](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/377) and [Quest as developer mode](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/28)
- [x] Configure and compile classic Android Application
- [ ] Workshop: Create android application
- [x] Configure and compile Oculus Quest application
  - [ ] Create the [AndroidManifest.xml](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/376)
- [x] Explore OVRPrefab, OVRMAnager, OVRInput
  - [x] [Oculus Input](https://docs.unity3d.com/Manual/OculusControllers.html)
- [ ] Workshop: What do you want to see become real by using VR?
- [ ] Demo: Use of ALVR with Steam VR
- [ ] Demo: Use of VRidge with Steam VR
- [ ] Challenge: Make the Oculus Rift work on the formation center PC
- [ ] Workshop: Use AlVR or VRidge on your Quest or on your phone.

## Links
- [ALVR](https://github.com/polygraphene/ALVR/releases)
- [SideQuest](https://github.com/the-expanse/SideQuest/releases)
- [Rift Cat](https://riftcat.com/vridge)
  - [On Google](https://play.google.com/store/apps/details?id=com.riftcat.vridge2&gl=BE)
- [Virtual Desktop](https://www.vrdesktop.net/)
- [Video: AlVR and Rift cat](https://www.youtube.com/watch?v=PD_MobYv7-o)

## Workshop reminder



``` cs
//VR
        float isTriggerDownValue = OVRInput.Get(OVRInput.Axis1D.PrimaryIndexTrigger, OVRInput.Controller.RTouch);
        Vector2 joystick = OVRInput.Get(OVRInput.Axis2D.PrimaryThumbstick, OVRInput.Controller.RTouch);
        if(joystick==Vector2.zero)
            joystick = OVRInput.Get(OVRInput.Axis2D.PrimaryTouchpad, OVRInput.Controller.RTouch);
        bool isTriggerDown = OVRInput.Get(OVRInput.Button.PrimaryIndexTrigger, OVRInput.Controller.RTouch);
//ANDROID
        Vector3 accelerometer = Input.acceleration;
        int numberOfFingerOnScreen = Input.touchCount;
        // If you want to say the user he don't have luck.
        bool hasGyro = SystemInfo.supportsGyroscope; 
        Quaternion gyroDirection = Input.gyro.attitude;
        Vector3 gravityApplied= Input.gyro.gravity;

        Touch touching = Input.GetTouch(0);
        Vector3 screenPosition = touching.position;
```
