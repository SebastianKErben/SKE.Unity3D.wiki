The Singleton namespace contains two classes: SingletonBehaviour and SingletonEternal. Both are derived from [Unity3D's MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) and you can use them whenever you want to make sure only one instance of your object exists at a time; an usual example would be the audio manager of your game.

They only differ in how they behave on scene switching: SingletonBehaviour instances will be destroyed on scene switches while SingletonEternal instances will survive scene switches.

To use them, just exchange 

    public class MyGoScript : MonoBehaviour {

with 

    public class MyGoScript : SingletonBehaviour<MyGoScript> { 

or 

    public class MyGoScript : SingletonEternal<MyGoScript> { 


Both Singletons can be accessed from other classes by 

    MyGoScript.Instance 

and they provide one method to override:

    public override void SingletonAwake()

which will be called only once if the instance of your Singleton object is the "correct" one.
Take a look at Examples/Singleton to learn more about how to use the Singleton classes.