The InputHelper namespace contains three classes derived from SingletonEternal.

_Locating_ aims to provide easy access to location based tracking. You first want to create a method that takes no parameters and returns no values like

    void PrintOnLocation () {
        Debug.Log("Wow, we just used location services!");
    }

You then want to subscribe to the

    Locating.LocationFinished

event so your method gets called every time a location request has been executed successfully. You can do that in the Start method of a [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) class for example

    Locating.LocationFinished += PrintOnLocation;

**Remember to also deregister in the destructor of your class or in the OnDestroy method of a MonoBehaviour class!**

    Locating.LocationFinished -= PrintOnLocation;

You can always check if location based services are working by calling 

    Locating.Instance.LocationPossible

Start the location process by calling 

    Locating.Instance.CheckInput

for example in a MonoBehaviour's Update method. As soon as the location has been finished successfully, all methods subscribed to the LocationFinished even will be called.

You can get the full location info by calling

    Locating.Instance.LatestInfo

which will return a Unity3D [LocationInfo](https://docs.unity3d.com/ScriptReference/LocationInfo.html) object. If you just care about latitude, longitude and altitude you can also use

    Locating.Instance.LatestLocation

which will return a Unity3D [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) with x -> latitude, y -> longitude, z -> altitude.

_Swiping_ is a singleton that provides an easy way to check for swipe movements. Similar to the Locating class, events are used to execute methods on swiping. The events are

    Swiping.SwipingDown

    Swiping.SwipingLeft

    Swiping.SwipingRight

    Swiping.SwipingUp

Also similar to Locating, you want to call

    Swiping.Instance.CheckInput

to execute the swiping checks. However, CheckInput can take two optional parameters this time

    Swiping.Instance.CheckInput(int index, bool mouse)

index defaults to 0 and can be set to a number between 0 and 9 to check for different touch events, since most displays nowadays support multitouch.

**Keep in mind, that you shouldn't check for different indices in the same timeframe! Swiping is only for checking on one input at a time!**

mouse can be set to true to check for swipes with mouse input. A mouse swipe is done by pressing a mouse button, holding it down, moving the mouse and then releasing the button. If you want to use mouse, you also need to specifiy which mouse button you want to check for; index is used for that and 0 will be the first mouse button which usually is the left one.

Internally, Swiping uses Unity3D's [Camera](https://docs.unity3d.com/ScriptReference/Camera.html) to track the direction. It is recommended that you set it via

    Swiping.Instance.CurrentCamera

otherwise, the singleton will attempt to use Camera.main which is not failsave if no Camera is flagged as main and adds an overhead everytime it gets called.

You can also set a threshold value so a swipe will need to have a certain length to be registere as a swipe. You can do that by setting

    Swiping.Instance.SwipeThreshold

The third singleton InputHelper is _Touching_. This is used to check for touches of 3D or 2D object with colliders in Unity3D's 3D space. Again, there is an event you can subscribe to

    Touching.ObjectTouched

and the method

    Touching.Instance.CheckInput(int index, bool mouse);

Similar to Swiping, Touching uses Camera so you want to set

    Touching.Instance.RaycastCamera

You can also set the depth threshold of the raycast which by default is set to infinity but you may want to work with something more conservative for example if your scene depth is limited to 42:

    Touching.Instance.DepthThreshold = 42f;

When the ObjectTouched event is fired, you can get the info about what has been touched from

    Touching.Instance.LatestTouch

which will return a Unity3D [RaycastHit](https://docs.unity3d.com/ScriptReference/RaycastHit.html) structure.
Additionally, you can access the property

    Touching.Instance.WorldCoordinates

to get the last registered world coordinates after a touch. This is independent from a raycast hit and will always tell you, where in Unity3D's space a click has occured (this is in relation to the camera's near clipping plane).

You can find examples in Examples/InputHelper and Unit tests for the underlying swipe operator in Editor/Tests/InputHelper.