#Index
- [Introduction](#introduction)
- [Drag](#drag)

#Introduction
The long press gesture will be detected when a single finger touches the screen for a minimum time without moving.

*You are able to move the finger without releasing the finger, but this will reset the gesture detection in the new position*

There are two previous steps to start using the swipe gesture detection system:

+ Import the namespace `StyloGesture`.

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
		public override void OnDragDetected (Vector2 screenPosition, Vector2 direction)
		{
			Debug.Log("Actual touch position : " + screenPosition + 
                                  " direction: " + direction);
		}
```