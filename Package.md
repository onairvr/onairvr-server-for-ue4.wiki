onAirVR Server for Unreal Engine 4 supports only 64bit architecture. So you must package your project only for “Windows (64-bit)”.



![Figure 15.](https://github.com/onairvr/onairvr-server-for-ue4/wiki/images/fig15.png)



And you have to distribute the built application with the dependent library as below :
* **cudart64_102.dll**
  * *C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v10.2\bin\cudart64_102.dll* (Put into *“[Your Game Name]\Binaries\Win64\”*)


Finally, an onAirVR server license file must be in the directory the executable is in. You can use *onairvr.license* - which is in *onAirVRServer/Resources* - included in our plugin.



![Figure 16.](https://github.com/onairvr/onairvr-server-for-ue4/wiki/images/fig16.png)

