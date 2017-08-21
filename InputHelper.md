The InputHelper namespace contains three classes derived from SingletonEternal.

_Locating_ aims to provide easy access to location based tracking. You first want to create a method that takes no parameters and returns no values like

`void PrintOnLocation () {`
  `Debug.Log("Wow, we just used location services!");`
`}`

You then want to subscribe to the

`Locating.LocationFinished`

event so your method gets called every time a location request has been executed successfully. You can do that in the Start method of a [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) class for example

`Locating.LocationFinished += PrintOnLocation;`

**Remember to also deregister in the destructor of your class or in the OnDestroy method of a MonoBehaviour class!**

`Locating.LocationFinished -= PrintOnLocation;`

You can always check if location based services are working by calling 

`Locating.Instance.LocationPossible`

Start the location process by calling 

`Locating.Instance.CheckInput`

for example in a MonoBehaviour's Update method. As soon as the location has been finished successfully, all methods subscribed to the LocationFinished even will be called.

You can get the full location info by calling

`Locating.Instance.LatestInfo`

which will return a Unity3D [LocationInfo](https://docs.unity3d.com/ScriptReference/LocationInfo.html) object. If you just care about latitude, longitude and altitude you can also use

`Locating.Instance.LatestLocation`

which will return a Unity3D [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) with x -> latitude, y -> longitude, z -> altitude.

