#Index
- [Introduction](#introduction)
- [Double Tap](#double-tap)
- [Parameters](#parameters)

#Introduction
The tap gesture will be detected when a single finger touches the screen. It works with a time gap, which defines the time between taps. If you tap before this time is over, the second tap will override the first one. 

There are two previous steps to start using the swipe gesture detection system:

+ Import the namespace `StyloGesture`.

``` c#
using StyloGestures;
```

+ You must inherit from `SwipeGesture` Don't worry if you need `MonoBehaviour`, `DoubleTapGesture` already inherits from it.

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