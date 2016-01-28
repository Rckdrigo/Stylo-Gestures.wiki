#Index
- [Introduction](#introduction)
- [Simple Tap](#simple-tap)
- [Parameters](#parameters)
- [Using listeners](#using-listeners)
- [Unity events](#unity-events)

#Introduction
The tap gesture will be detected when a single finger touches the screen. It works with a time gap, which defines the maximum time the finger can stay in the screen. 

There are two previous steps to start using the swipe gesture detection system:

+ Import the namespace `StyloGestures`.

``` c#
using StyloGestures;
```

+ You must inherit from `TapGesture` Don't worry if you need `MonoBehaviour`, `TapGesture` already inherits from it.

```c#
public class YourClassName : TapGesture{}
```

#Simple Tap
In order to use `OnSingleTapDetected` method you should override de method of the parent class. 

```c#
		public override void OnSingleTapDetected ()
		{ 
			Debug.Log("Simple tap!");
		}
```

#Parameters
You can handle 1 parameter:
+ `timeGap`: it defines the maximum time the finger can stay in the screen. 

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
			TapGesture.OnTapEvent += DoSomething;
		}
```

+ Finally, don't forget to unsubscribe the event.
```c#
        void OnDestroy()
        {
            TapGesture.OnTapEvent -= DoSomething;
        }
```

# Unity events
The easiest method of using the gestures detection is using the Unity Event system.

+ First you need to add the component from the `AddComponent/Stylo Gestures` menu. 

![](http://i.imgur.com/7Ussbc4.png)

+ Then select the component of `TapGestureEvent`.

![](http://i.imgur.com/yV1WTkh.png)

+ You add a new listener to the event with the `+` button on the bottom of the component. Here you must select a `GameObject` and choose a public method of all the different components it has. The method will be executed whenever the event is invoked.

![](http://i.imgur.com/PA49gml.png)

+ If you need the `TapGestureEvent` attributes, they are available as static.

```c#
	public void TestMethod()
	{
		Vector2 position = TapGestureEvent.lastTapPosition;
		Debug.Log("Tap position: " + position);
	}
```