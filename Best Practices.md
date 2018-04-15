## <a name="setting-user-id-in-onairvr-app">Setting User ID In onAirVR App</a>
There might be cases where an onAirVR server application need to know actually what onAirVR client is connected. For example if you plan to integrate an outside-in positional tracking system into your onAirVR contents for multiple players, you need to match an onAirVR client to the rigid body which tracks the HMD of that client in the positional tracking system. We provide a way to assign a User ID to an onAirVR client to solve such problems.

This is how to assign a User ID in onAirVR App :
1. Swipe up Touchpad while focusing IP Address input field, then User ID input field appears.
2. Enter a number as a User ID which you want to assign, then click Play button.
3. You can get the User ID from [UAirVRClientConfig.UserID](/onairvr/onairvr-server-for-ue4/wiki/API-References#uairvrclientconfig-userid) variable.



![Figure 17.](/onairvr/onairvr-server-for-ue4/wiki/images/fig17.png)