#Index
- [Introduction](#introduction)
- [Simple Tap](#simple-tap)
- [Parameters](#parameters)

#Introduction
The swipe gesture will be detected when the first finger that touched the screen moves a minimum distance in a defined maximum time without separating from the touch screen. 

There are two previous steps to start using the swipe gesture detection system:

+ Import the namespace `StyloGesture`.

``` c#
using StyloGestures;
```

+ You must inherit from `SwipeGesture` Don't worry if you need `MonoBehaviour`, `TapGesture` already inherits from it.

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