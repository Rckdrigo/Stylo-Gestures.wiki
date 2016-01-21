#Index
- [Introduction](#introduction)
- [Long Press](#long-press)
- [Parameters](#parameters)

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