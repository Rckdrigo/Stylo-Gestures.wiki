#Index
- [Introduction](#introduction)
- [Drag](#drag)
- [Using listeners](#using-listeners)
- [Unity events](#unity-events)

#Introduction
The drag gesture will be detected when a single finger touches the screen without releasing it. This will return the user the finger position in screen coordinates and the last movement direction.

There are two previous steps to start using the swipe gesture detection system:

+ Import the namespace `StyloGestures`.

``` c#
using StyloGestures;
```

+ You must inherit from `DragGesture` Don't worry if you need `MonoBehaviour`, `DragGesture` already inherits from it.

```c#
public class YourClassName : DragGesture{}
```

#Drag
In order to use `OnDragDetected` method you should override de method of the parent class. 

```c#
	public override void OnDragDetected(Vector2 screenPosition, Vector2 direction)
	{
		Debug.Log("Position: " + screenPosition + " direction: " + direction);
	}
```

#Using listeners
An other way of using the gesture is using an event listener.
+ First you must include the `StyloGestures` libraries.
```c#
using StyloGestures;
```

+ Then you can create your method.
```c#
		void DoSomething(Vector2 actualPosition, Vector2 actualDirection)
		{
			Debug.Log("Doing something");
		}
```

+ After that you must subscribe to the event wherever you want to start listening, for example the `Start` method.
```c#
		void Start()
		{
			DragGesture.OnDragGestureEvent += DoSomething;
		}
```

+ Finally, don't forget to unsubscribe the event.
```c#
        void OnDestroy()
        {
            DragGesture.OnDragEvent -= DoSomething;
        }
```

# Unity events
The easiest method of using the gestures detection is using the Unity Event system.

+ First you need to add the component from the `AddComponent/Stylo Gestures` menu. 

![](http://i.imgur.com/7Ussbc4.png)

+ Then select the component of `DragGestureEvent`.

![](http://i.imgur.com/OADBAHv.png)

+ You add a new listener to the event with the `+` button on the bottom of the component. Here you must select a `GameObject` and choose a public method of all the different components it has. The method will be executed whenever the event is invoked.

![](http://i.imgur.com/fdAXmTR.png)

+ If you need the `DragGestureEvent` attributes, they are available as static.

```c#
	public void TestMethod()
	{
		Vector2 position = DragGestureEvent.position;
		Debug.Log("Drag position: " + position);
	}
```