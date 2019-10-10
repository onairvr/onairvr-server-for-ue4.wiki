## <a name="how-onairvr-server-works">How onAirVR Server Works</a>
onAirVR Server is of a form of UE4 VR plugin so the server starts up when an onAirVR server application starts to play in VR mode. Then,
1. If the onAirVR App on a mobile VR device connects to the onAirVR server application,
2. The server in *onAirVRServer* module establishes a session and finds an available local player. Then
3. Binds the local player to the session.
4. Data from the client - such as the HMD orientation, input device values, etc. - are applied to the local player through the session.
5. Meanwhile UE4 renderer renders the views of the player to video frames then encodes and sends the video frames back to the client.



![Figure 5.](/onairvr/onairvr-server-for-ue4/wiki/images/fig5.png)



<br><br>
## <a name="player-state">Player State</a>
Each player has two states - “Bound” and “Activated” - which indicate in which status the client of each player is. See the below table which shows how each state changes as a user uses its client HMD. You can query the values of these states using [UAirVRServerFunctionLibrary.IsPlayerBound()](/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrserverfunctionlibrary-isplayerbound) and [UAirVRServerFunctionLibrary.IsPlayerActivated()](/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrserverfunctionlibrary-isplayeractivated).

| Actions | Bound | Activated |
|------|------|------|
| 0. Initial status | FALSE | FALSE |
| 1. The user connects then<br>a local player is bound to the client through a session | **TRUE** | FALSE |
| 2. The user puts on the HMD | **TRUE** | **TRUE** |
| 3. The user takes off the HMD | **TRUE** | FALSE |
| 4. The user disconnects then the local player is unbounded | FALSE | FALSE |



<br><br>
## <a name="server-configuration">Server Configuration</a>
You can override network configuration and video encoding parameters in “Plugins - onAirVR Server” section of Project Settings.



![Figure 6.](/onairvr/onairvr-server-for-ue4/wiki/images/fig6.png)


| Key | Value |
|----|----|
| License File | the path of an onAirVR server license file which the built executable will use. (In editor, *onAirVRServer/Resources/noncommercial.license* is used always. See [“Package”](/onairvr/onairvr-server-for-ue4/wiki/Package) for detail.) |
| Max Client Count | the maximum number of clients which can be connected simultaneously |
| Port | onAirVR server port number |
| Video Bitrate | bit rate in which to encode video for each client (bps) | Max Frame Rate | maximum frame rate in which to encode video for each client (fps) |
| Default Frame Rate | default frame rate in which to encode video for each client (fps) |
| Broadcast Audio To All Players | If true, broadcast the audio of the master submix to all players (UE4 audio mixer feature required) |



<br><br>
## <a name="multiple-players">Multiple Players</a>
onAirVR server acts like a video streaming server which streams realtime-rendered video frames to clients. So it’s possible that two or more clients are connecting and playing simultaneously. To make your project work with multiple clients, you just need to :
1. Override the maximum client count to two or more in Project Settings.
2. Create more than one local players.

When *onAirVRServer* module finds a local player to bind a client, it selects a player which controller ID is
1. Same with the User ID of the client (See [“Best Practice - Setting User ID in onAirVR App”](/onairvr/onairvr-server-for-ue4/wiki/Best-Practices))
2. Or the lowest one of the controller IDs of all available local players.

It is worth noting that UE4 split screen feature is used on how the server display is shown. Please see “B_Multiplayer” map in our sample project for a multiplayer example.



![Figure 7.](/onairvr/onairvr-server-for-ue4/wiki/images/fig7.png)



#### Note
There is a limitation on the number of encoding sessions depending on your graphics card. 
For example, NVIDIA Geforce graphics cards allow up to two encoding sessions due to licensing restrictions. In this case you must not make your content available for more than two clients simultaneously.



<br><br>
## <a name="camera-rig-tracking-models">Camera Rig Tracking Models</a>
[FAirVRTrackingModelType](/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrserverfunctionlibrary-setcamerarigtrackingmodel) defines how the eye cameras of a camera rig move along with the pose of HMD. You can choose one of tracking models for each local player through [UAirVRServerFunctionLibrary.SetCameraRigTrackingModel()](/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrserverfunctionlibrary-setcamerarigtrackingmodel) :
1. Head
  * This tracking model follows the head model of mobile VR of your onAirVR client HMD, which commonly includes eye height (from neck), eye depth and interpupillary distance. You might want to read Oculus developer documentation for the head model of onAirVR App for Oculus Mobile.
2. InterpupillaryDistanceOnly
  * Two eye cameras rotate along with the pose of onAirVR client HMD, while keeping the interpupillary distance. You may consider this as Head model without eye height and eye depth.

And there is one more model which is specifically designed for external motion tracking system integration like OptiTrack, etc. By attaching a tracker device onto your onAirVR client HMD you can achieve 6DOF mobile VR experience.
3. ExternalTracker
  * Eye cameras follow a tracker transform which is tracked by external motion tracking system.
  * Update the location and rotation of the tracker which tracks the center position of eyes for every frame through [UAirVRServerFunctionLibrary.UpdateCameraRigExternalTrackerLocationAndRotation()](/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrserverfunctionlibrary-updatecamerarigexternaltrackerlocationandrotation).



<br><br>
## <a name="input">Input</a>
onAirVR Server for UE4 trys to bind most input keys of input devices of onAirVR client to common UE4 input keys (For the case that there is no appropriate UE4 input key to bind, there are also a few onAirVR specific input keys). So you can get onAirVR input values through all the common input handling ways of UE4.



![Figure 8.](/onairvr/onairvr-server-for-ue4/wiki/images/fig8.png)



Currently onAirVR mobile app supports GearVR Touchpad, Xbox Controller and GearVR Controller. The below figures describe input bindings of each input device. Also note that you can get the pose of input devices which pose is tracked by sensor - HMD and GearVR Controller - using [UAirVRServerFunctionLibrary.GetTrackedDeviceOrientationAndPosition()](/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrserverfunctionlibrary-gettrackeddeviceorientationandposition).

* GearVR Touchpad

![Figure 9.](/onairvr/onairvr-server-for-ue4/wiki/images/fig9.png)



* XBox Controller

![Figure 10.](/onairvr/onairvr-server-for-ue4/wiki/images/fig10.png)



* GearVR Controller

![Figure 11.](/onairvr/onairvr-server-for-ue4/wiki/images/fig11.png)



<br><br>
## <a name="umg-ui-integration-for-tracked-devices">Unreal Motion Graphics (UMG) UI Integration For Tracked Devices</a>
###### (experimental)
Like camera view point or mouse pointer in desktop UI environment, tracked devices - HMD or tracked controller -  are usually used as pointing devices in mobile VR UI. onAirVR integrates such tracked devices into UMG UI system. By placing one of onAirVR widget interaction components in your player pawn you can interact with 3D widgets in the scene. The below table shows which onAirVR widget interaction component tracks which tracked device, and see “C_Pointer” sample map for an example of how to use in detail.

| onAirVR Widget Interaction Component | Tracked Device |
|----|----|
| AirVRGazePointer | HMD |
| AirVRTrackedControllerPointer | tracked controller |
| AirVRAutoSelectPointer | tracked controller if available; HMD else |



![Figure 12.](/onairvr/onairvr-server-for-ue4/wiki/images/fig12.png)



<br><br>
## <a name="audio">Audio</a>
###### (experimental)
The audio mixer feature in UE 4.16 or above allows onAirVR Server to send “stereo” audio rendered by Unreal audio engine to clients through **SubmixEffectSubmixAirVRServerAudioSend** submix effect. Using this submix effect you can send raw audio data passing through your submix to the client of a specific local player, or broadcast to all connected clients. See [FSubmixEffectSubmixAirVRServerAudioSendSettings](/onairvr/onairvr-server-for-ue4/wiki/API-References#fsubmixeffectsubmixairvrserveraudiosendsettings) in [“API Reference”](/onairvr/onairvr-server-for-ue4/wiki/API-References#fsubmixeffectsubmixairvrserveraudiosendsettings) about the setting values of the submix effect for detail.



![Figure 13.](/onairvr/onairvr-server-for-ue4/wiki/images/fig13.png)



![Figure 14.](/onairvr/onairvr-server-for-ue4/wiki/images/fig14.png)



By default, onAirVRServer module adds the submix effect to the master submix and broadcast audio to all the clients of local players. So you need to turn off “Broadcast Audio To All Players” in “Plugin - onAirVR Server” of Project Settings if you want to use your own submix. Don’t forget that you must enable audio mixer feature, as you can see in [“Quick Start”](/onairvr/onairvr-server-for-ue4/wiki/Quick-Start).

For advanced audio application, you might want to see the code of *FSubmixEffectSubmixAirVRServerAudioSend*, in which it takes raw audio data passing through the submix effect then send them to clients using [UAirVRServerFunctionLibrary.SendAudioFrame()](/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrserverfunctionlibrary-sendaudioframe). You can use this method if you want to send your own raw audio directly, for example in the case you are using a 3rd-party or your own audio engine.
