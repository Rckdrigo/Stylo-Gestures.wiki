#Index
- [Introduction](#introduction)
- [Double Tap](#double-tap)
- [Parameters](#parameters)
- [Using listeners](#using-listeners)
- [Unity events](#unity-events)

#Introduction
The double tap gesture will be detected when a single finger touches the screen twice. It works with a time gap, which defines the maximum time the user have to tap twice the screen.

There are two previous steps to start using the swipe gesture detection system:

+ Import the namespace `StyloGestures`.

``` c#
using StyloGestures;
```

+ You must inherit from `DoubleTapGesture` Don't worry if you need `MonoBehaviour`, `DoubleTapGesture` already inherits from it.

```c#
public class YourClassName : DoubleTapGesture{}
```

#Double Tap
In order to use `OnDoubleTapDetected` method you should override de method of the parent class. 

```c#
	public override void OnDoubleTapDetected ()
	{ 
		Debug.Log("Double tap!");
	}
```

#Parameters
You can handle 1 parameter:
+ `timeGap`: it defines the maximum time you have to do 2 taps to consider it as a double tap.

*The parameter appears in the unity editor, in the script you are implementing the gesture.*

#Using listeners
An other way of using the gesture is using an event listener.
+ First you must include the `StyloGestures` libraries.
```c#
using StyloGestures;
```

+ Then you can create your method.
```c#
		void DoSomething()
		{
			Debug.Log("Doing something");
		}
```

+ After that you must subscribe to the event wherever you want to start listening, for example the `Start` method.
```c#
		void Start()
		{
			DoubleTapGesture.OnDoubleTapEvent += DoSomething;
		}
```

+ Finally, don't forget to unsubscribe the event.
```c#
        void OnDestroy()
        {
            DoubleTapGesture.OnDoubleTapEvent -= DoSomething;
        }
```

# Unity events
The easiest method of using the gestures detection is using the Unity Event system.

+ First you need to add the component from the `AddComponent/Stylo Gestures` menu. 

![](http://i.imgur.com/7Ussbc4.png)

+ Then select the component of `DoubleTapGestureEvent`.

![](http://i.imgur.com/a2yrKcP.png)

+ You add a new listener to the event with the `+` button on the bottom of the component. Here you must select a `GameObject` and choose a public method of all the different components it has. The method will be executed whenever the event is invoked.

![](http://i.imgur.com/WGpNJXN.png)