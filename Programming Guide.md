## <a name="how-onairvr-server-works">How onAirVR Server Works</a>
onAirVR Server is of a form of UE4 VR plugin so the server starts up when an onAirVR server application starts to play in VR mode. Then,
1. If the onAirVR App on a mobile VR device connects to the onAirVR server application,
2. The server in *onAirVRServer* module establishes a session and finds an available local player. Then
3. Binds the local player to the session.
4. Data from the client - such as the HMD orientation, input device values, etc. - are applied to the local player through the session.
5. Meanwhile UE4 renderer renders the views of the player to video frames then encodes and sends the video frames back to the client.



![Figure 5.](https://github.com/onairvr/onairvr-server-for-ue4/wiki/images/fig5.png)



<br>

## <a name="player-state">Player State</a>
Each player has two states - “Bound” and “Activated” - which indicate in which status the client of each player is. See the below table which shows how each state changes as a user uses its client HMD. You can query the values of these states using [UAirVRServerFunctionLibrary.IsPlayerBound()](/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrserverfunctionlibrary-isplayerbound) and [UAirVRServerFunctionLibrary.IsPlayerActivated()](/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrserverfunctionlibrary-isplayeractivated).

| Actions | Bound | Activated |
|------|------|------|
| 0. Initial status | FALSE | FALSE |
| 1. The user connects then<br>a local player is bound to the client through a session | **TRUE** | FALSE |
| 2. The user puts on the HMD | **TRUE** | **TRUE** |
| 3. The user takes off the HMD | **TRUE** | FALSE |
| 4. The user disconnects then the local player is unbounded | FALSE | FALSE |



<br>

## <a name="server-settings">Server Settings</a>
You can set the server settings including network configuration and rendering framerate in “Plugins - onAirVR Server” section of Project Settings.



![Figure 6.](https://github.com/onairvr/onairvr-server-for-ue4/wiki/images/fig6.png)


| Key | Value |
|----|----|
| License File | the path of an onAirVR server license file which the built executable will use. (In editor, *onAirVRServer/Resources/onairvr.license* is used always. See [“Package”](/onairvr/onairvr-server-for-ue4/wiki/Package) for detail.) |
| Max Client Count | the maximum number of clients which can be connected simultaneously |
| Port | onAirVR server port number |
| Use Adaptive Frame Rate | Enable [Adaptive Framerate](/onairvr/onairvr-server-for-ue4/wiki/Programming-Guide#adaptive-framerate) |
| Min Frame Rate | The minimum rendering framerate when no client is connected |
| Disable Audio | If true, does not send audio to clients. Instead you should send raw audio data using [UAirVRServerFunctionLibrary::SendAudioFrame](https://github.com/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrserverfunctionlibrary-sendaudioframe)|

<br>

## <a name="adaptive-framerate">Adaptive Framerate</a>
(Though only Oculus Quest is officially supported) each client may have its own appropriate video framerate, so onAirVR server needs to vary its rendering framerate for the current client. If *Adaptive Framerate* in Project Settings is enabled, onAirVR server turns VSync off and dynamically adjusts the application framerate to the video framerate requested by the client.

<br>

## <a name="input">Input</a>
onAirVR Server for UE4 tries to follow the input mapping Oculus VR provides. See the input keys which start with *"onAirVR Controller"* on the editor to know which input values onAirVR currently supports.

![Figure 8.](https://github.com/onairvr/onairvr-server-for-ue4/wiki/images/fig8.png)

In UE 4.23 or below, the input keys which start with *"Motion Controller"* are supported.

In UE 4.24 or above, you must use the input keys which start with *"onAirVR Controller"*.

Please read [Oculus Quest documentation - Mapping Oculus Controller Input to Blueprint Events](https://developer.oculus.com/documentation/unreal/unreal-controller-input-mapping-reference/) to see how each axis or button is mapped to Oculus Touch.


<br>

## <a name="umg-ui-integration-for-tracked-devices">Unreal Motion Graphics (UMG) UI Integration</a>
Like camera view point or mouse pointer in desktop UI environment, the hand controllers are usually used as pointing devices in mobile VR UI. onAirVR integrates such tracked devices into UMG UI system. By placing a *UWidgetInteractionComponent* under a [UAirVRMotionControllerComponent](https://github.com/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrmotioncontrollercomponent) in your player pawn, you can interact with 3D widgets in the scene. 

Please see “B_Pointer” sample map and "PointerPlayer" blueprint for an example of how to use in detail.


![Figure 12.](https://github.com/onairvr/onairvr-server-for-ue4/wiki/images/fig12.png)


<br>

## <a name="haptic">Haptic</a>
Most haptic functions in UE4 also works for onAirVR. 

* [Set Haptics By Value](https://docs.unrealengine.com/en-US/BlueprintAPI/Game/Feedback/SetHapticsbyValue/index.html)
* [Play Haptic Effect](https://docs.unrealengine.com/en-US/BlueprintAPI/Game/Feedback/PlayHapticEffect/index.html)
* [Set Force Feedback Effect](https://docs.unrealengine.com/en-US/BlueprintAPI/ForceFeedback/SetForceFeedbackEffect/index.html)
  * Small servo value affects the frequency
  * Large servo value affects the amplitude

<br>

## <a name="audio">Audio</a>
The audio mixer feature in UE 4.16 or above allows onAirVR Server to send “stereo” audio rendered by Unreal audio engine to clients through **SubmixEffectSubmixAirVRServerAudioSend** submix effect. Using this submix effect you can send raw audio data passing through your submix to the client of a specific local player, or broadcast to all connected clients. See [FSubmixEffectSubmixAirVRServerAudioSendSettings](/onairvr/onairvr-server-for-ue4/wiki/API-References#fsubmixeffectsubmixairvrserveraudiosendsettings) in [“API Reference”](/onairvr/onairvr-server-for-ue4/wiki/API-References#fsubmixeffectsubmixairvrserveraudiosendsettings) about the setting values of the submix effect for detail.



![Figure 13.](https://github.com/onairvr/onairvr-server-for-ue4/wiki/images/fig13.png)



![Figure 14.](https://github.com/onairvr/onairvr-server-for-ue4/wiki/images/fig14.png)



By default, onAirVRServer module adds the submix effect to the master submix and broadcast audio to all the clients of local players. So you need to check “Disable Audio” in “Plugin - onAirVR Server” of Project Settings if you want to use your own submix. 

In UE 4.20 or below, don’t forget that you must enable audio mixer feature, as you can see in [“Quick Start”](/onairvr/onairvr-server-for-ue4/wiki/Quick-Start).

For advanced audio application, you might want to see the code of *FSubmixEffectSubmixAirVRServerAudioSend*, in which it takes raw audio data passing through the submix effect then send them to clients using [UAirVRServerFunctionLibrary.SendAudioFrame()](/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrserverfunctionlibrary-sendaudioframe). You can use this method if you want to send your own raw audio directly, for example in the case you are using a 3rd-party or your own audio engine.


<br>

## <a name="multiple-players">Multiple Players</a>
Multiple player controllers are not recommended any more, because VR rendering optimization such as VR instanced stereo does not work properly.

<br>

## <a name="camera-rig-tracking-models">Camera Rig Tracking Models</a>
This feature is going to be deprecated. Please use the default model *Head* only.
