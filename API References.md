### <a name="uairvrserverfunctionlibrary">UAirVRServerFunctionLibrary</a>
Provides various onAirVR specific methods including getting the data of each player such as states or head pose, adjusting video bitrate, sending audio frame and so on.



##### Static Functions
<a name="uairvrserverfunctionlibrary-isplayerbound"></a>
```c++
bool IsPlayerBound(int32 PlayerControllerID)
```
* Returns true if the player of PlayerControllerID is bound to a client. (See [“Programming Guide - Player State”](/onairvr/onairvr-server-for-ue4/wiki/Programming-Guide#player-state) section for detail)
* Parameters
  * *PlayerControllerID* : the controller ID of a player

<a name="uairvrserverfunctionlibrary-isplayeractivated"></a>
```c++
bool IsPlayerActivated(int32 PlayerControllerID)
```
* Returns true if the player of PlayerControllerID is activated. (See [“Programming Guide - Player State”](/onairvr/onairvr-server-for-ue4/wiki/Programming-Guide#player-state) section for detail)
* Parameters
  * *PlayerControllerID* : the controller ID of a player

<a name="uairvrserverfunctionlibrary-getconfig"></a>
```c++
bool GetConfig(int32 PlayerControllerID, UAirVRClientConfig*& Config)
```
* Returns the configuration values requested from the client to which a player is bound.
* Return Value
  * true if succeeded to get the config. (note that only a bound player has a config.)
* Parameters
  * *PlayerControllerID* : the controller ID of a player
  * *Config* : out parameter for the configuration values

<a name="uairvrserverfunctionlibrary-getorientationandposition"></a>
```c++
void GetOrientationAndPosition(int32 PlayerControllerID, FRotator& Rotation, FVector& Position)
```
* Gets the head pose of a player
* Parameters
  * *PlayerControllerID* : the controller ID of a player
  * *Rotation* : the relative orientation of the head of the player
  * *Position* : the relative position of the center of two eyes of the player 

<a name="uairvrserverfunctionlibrary-resetorientationandposition"></a>
```c++
void ResetOrientationAndPosition(int32 PlayerControllerID)
```
* Resets the head orientation of a player to identity.
* Parameters
  * PlayerControllerID : the controller ID of a player

<a name="uairvrserverfunctionlibrary-adjustbitrate"></a>
```c++
void AdjustBitrate(int32 PlayerControllerID, int32 BitrateInKbps)
```
* Adjusts encoding bit rate of video frames to send to the client of a player.
* Parameters
  * *PlayerControllerID* : the controller ID of a player
  * *BitrateInKbps* : video encoding bitrate in “kbps” (1 kbps = 1000 bps)

<a name="uairvrserverfunctionlibrary-disconnect"></a>
```c++
void Disconnect(int32 PlayerControllerID)
```
* Disconnects from the connected client of a player.
* Parameters
  * *PlayerControllerID* : the controller ID of a player

<a name="uairvrserverfunctionlibrary-isinputdeviceavailable"></a>
```c++
bool IsInputDeviceAvailable(int32 PlayerControllerID, FAirVRInputDevice Device)
```
* Returns whether an input device of the client to which a player is bound is available. 
* Return Value
  * true if the input device *Device* is available.
* Parameters
  * *PlayerControllerID* : the controller ID of a player
  * *Device* : the type of the input device
* **FAirVRInputDevice**
  * HeadTracker *(just tracks the head pose)*
  * Touchpad
  * Gamepad
  * TrackedController
  * LeftController
  * RightController

<a name="uairvrserverfunctionlibrary-gettrackeddeviceorientationandposition"></a>
```c++
void GetTrackedDeviceOrientationAndPosition(int32 PlayerControllerID, FAirVRInputDevice Device, FRotator& Rotation, FVector& Position)
```
* Gets the position and orientation of a tracked device.
* Parameters
  * *PlayerControllerID* : the controller ID of a player
  * *Device* : the type of the input device. *HeadTracker and TrackerController are available only.*
  * *Rotation / Position* : out parameters for relative position and orientation of the input device

<a name="uairvrserverfunctionlibrary-sendaudioframe"></a>
```c++
void SendAudioFrame(int32 PlayerControllerID, const float* Data, int SampleCount, int Channels, double TimeStamp);
void SendAudioFrameToAllPlayers(const float* Data, int SampleCount, int Channels, double TimeStamp)
```
* Sends raw audio data directly to the client of a player.
* Parameters
  * *PlayerControllerID* : the controller ID of a player
  * *Data* : raw audio data in which each sample is represented in float
  * *SampleCount* : the number of samples in Data
  * *Channels* : the number of channels. the first two channels are considered as left and right channels
  * *TimeStamp* : the timestamp of audio data (in seconds)

<a name="uairvrserverfunctionlibrary-setcamerarigtrackingmodel"></a>
```c++
void SetCameraRigTrackingModel(int32 PlayerControllerID, FAirVRTrackingModelType TrackingModelType)
```
* Set the camera rig tracking model of a player. (See [“Programming Guide - Camera Rig Tracking Models”](/onairvr/onairvr-server-for-ue4/wiki/Programming-Guide#camera-rig-tracking-models) for detail.)
* Parameters
  * *PlayerControllerID* : the controller ID of a player
  * *TrackingModelType* : a tracking model
* **FAirVRTrackingModelType**
  * Head
  * InterpupillaryDistanceOnly
  * ExternalTracker

<a name="uairvrserverfunctionlibrary-updatecamerarigexternaltrackerlocationandrotation"></a>
```c++
void UpdateCameraRigExternalTrackerLocationAndRotation(int32 PlayerControllerID, FVector Location, FRotator Rotation)
```
* Call this for every frame to update the location and rotation of a tracker if the camera rig tracking model of a player is ExternalTracker. (See [“Programming Guide - Camera Rig Tracking Models”](/onairvr/onairvr-server-for-ue4/wiki/Programming-Guide#camera-rig-tracking-models) for detail.)
* Parameters
  * *PlayerControllerID* : the controller ID of a player
  * *Location / Rotation* : the location and rotation of the tracker which tracks the center position of eyes

----



### <a name="uairvrclientconfig">UAirVRClientConfig</a>
Configuration values requested from a connected client, such as the arrangement of eyes, frame rate of video, etc. You can get these values for a local player using [UAirVRServerFunctionLibrary.GetConfig()](/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrserverfunctionlibrary-getconfig).



##### Variables
<a name="uairvrclientconfig-clienttype"></a>
```c++
EAirVRClientType ClientType
```
* The type of the client. *Always “Stereoscopic” currently.*

<a name="uairvrclientconfig-videowidth"></a>
```c++
int32 VideoWidth
```
* The width of video to send to the client.

<a name="uairvrclientconfig-videoheight"></a>
```c++
int32 VideoHeight
```
* The height of video to send to the client.

<a name="uairvrclientconfig-framerate"></a>
```c++
float FrameRate
```
* The frame rate of encoded video to send to the client.

<a name="uairvrclientconfig-ipd"></a>
```c++
float IPD
```
* The distance between the left and right eyes.

<a name="uairvrclientconfig-eyecenterposition"></a>
```c++
FVector EyeCenterPosition
```
* The offset from the root of the camera rig to the center of the two eye cameras.

<a name="uairvrclientconfig-userid"></a>
```c+
FString UserID
```
* User ID which is specified in onAirVR App. Read [“Best Practices”](/onairvr/onairvr-server-for-ue4/wiki/Best-Practices) for detail.

----


### <a name="fsubmixeffectsubmixairvrserveraudiosendsettings">FSubmixEffectSubmixAirVRServerAudioSendSettings</a>
Contains the setting values of **SubmixEffectSubmixAudioServerAudioSend** submix effect. Please read [“Programming Guide - Audio”](/onairvr/onairvr-server-for-ue4/wiki/Programming-Guide#audio) for detail.



##### Variables
<a name="fsubmixeffectsubmixairvrserveraudiosendsettings-playercontrollerid"></a>
```c++
int32 PlayerControllerID
```
* The controller ID of a local player bound to the client to which send raw audio data passing though this submix effect. 
  * Set to -1 if you want to broadcast to all connected clients.

