#Index
- [Introduction](#introduction)
- [Long Press](#long-press)
- [Parameters](#parameters)
- [Using listeners](#using-listeners)
- [Unity events](#unity-events) 

#Introduction
The long press gesture will be detected when a single finger touches the screen for a minimum time without moving. This will return the user the finger position in screen coordinates.

*You are able to move the finger without releasing the finger, but this will reset the gesture detection in the new position*

There are two previous steps to start using the swipe gesture detection system:

+ Import the namespace `StyloGestures`.

``` c#
using StyloGestures;
```

+ You must inherit from `LongPressGesture` Don't worry if you need `MonoBehaviour`, `LongPressGesture` already inherits from it.

```c#
public class YourClassName : LongPressGesture{}
```

#Long Press
In order to use `OnLongPressDetected` method you should override de method of the parent class. 

```c#
		public override void OnLongPressDetected (Vector2 screenPosition)
		{
			Debug.Log("Actual touch position: " + screenPosition);
		}
```

#Parameters
You can handle 1 parameter:
+ `minimumTime`: it defines the minimum time the finger may stay in the screen. 

*The parameter appears in the unity editor, in the script you are implementing the gesture.*

#Using listeners
An other way of using the gesture is using an event listener.
+ First you must include the `StyloGestures` libraries.
```c#
using StyloGestures;
```

+ Then you can create your method.
```c#
		void DoSomething(Vector2 actualPosition)
		{
			Debug.Log("Doing something in " + actualPosition);
		}
```

+ After that you must subscribe to the event wherever you want to start listening, for example the `Start` method.
```c#
		void Start()
		{
			LongPressGesture.OnLongPressEvent += DoSomething;
		}
```

+ Finally, don't forget to unsubscribe the event.
```c#
        void OnDestroy()
        {
            LongPressGesture.OnLongPressEvent -= DoSomething;
        }
```

# Unity events
The easiest method of using the gestures detection is using the Unity Event system.

+ First you need to add the component from the `AddComponent/Stylo Gestures` menu. 

![](http://i.imgur.com/7Ussbc4.png)

+ Then select the component of `LongPressGestureEvent`.

![](http://i.imgur.com/o2AxMUV.png)

+ You add a new listener to the event with the `+` button on the bottom of the component. Here you must select a `GameObject` and choose a public method of all the different components it has. The method will be executed whenever the event is invoked.

![](http://i.imgur.com/lrg2n6N.png)

+ If you need the `LongPressGestureEvent` attributes, they are available as static.

```c#
	public void TestMethod()
	{
		Vector2 position = LongPressGestureEvent.position;
		Debug.Log("Long Press position: " + position);
	}
```