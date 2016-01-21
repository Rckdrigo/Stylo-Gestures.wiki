#Index
- [Introduction](#introduction)
- [Drag](#drag)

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