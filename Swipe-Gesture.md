#Index
- [Introduction](#introduction)
- [Types of swipe](#types-of-swipe)
- [Parameters](#parameters)

#Introduction
The swipe gesture will be detected when the first finger that touched the screen moves a minimum distance in a defined maximum time without separating from the touch screen. 

*This swipe detection can handle continuous swipes without releasing the touch.*

There are two previous steps to start using the swipe gesture detection system:

+ Import the namespace `StyloGesture`.

``` c#
using StyloGestures;
```

+ You must inherit from `SwipeGesture` Don't worry if you need `MonoBehaviour`, `SwipeGesture` already inherits from it.

```c#
public class YourClassName : SwipeGesture{}
```

#Types of swipe
With Stylo Gestures you have several types swipe interpretations:

+ [Simple](#simple)
+ [Raw Vector](#raw-vector)
+ [Normalized Vector](#normalized-vector)
+ [Radian Angle](#radian-angle)
+ [Degree Angle](#degree-angle)

##Simple
The simple mode gives us the detected swipe as one of these four options:

* `SwipeDirection.Up`
* `SwipeDirection.Down`
* `SwipeDirection.Left`
* `SwipeDirection.Right`

In order to use `OnSwipeSimpleDetected` method you should override de method of the parent class.
```c#
	public override void OnSwipeSimpleDetected (SwipeDirection direction)
	{
		Debug.Log("Simple direction " + direction);
	}
```
##Raw Vector
The raw vector mode gives us the vector of 2 dimensions that is created by the difference both in x and y of the first and last positions of the swipe. 

In order to use `OnSwipeRawDetected` method you should override de method of the parent class.
```c#
	public override void OnSwipeRawDetected (Vector2 direction)
	{
		Debug.Log("Raw direction " + direction);	
	}	
```
##Normalized vector
The normalized vector mode gives us the vector of 2 dimensions resulting from the normalizing of the raw direction vector. This means the magnitude will always be 1.

In order to use `OnSwipeNormalizedDetected` method you should override de method of the parent class.
```c#
	public override void OnSwipeNormalizedDetected (Vector2 direction)
	{
		Debug.Log("Normalized direction " + direction);	
	}	
```
##Radian Angle
The radian angle mode gives us the angle of the swipe between the values of [-π,π]. Angles bellow the 0 radians value will be negative. Remember that 2π represents a complete round of the circumference.

In order to use `OnSwipeRadianDetected` method you should override de method of the parent class.
```c#
	public override void OnSwipeRadianDetected (float angle)
	{
		Debug.Log("Radian Angle : " + angle);
	}	
```
##Degree Angle
The radian angle mode gives us the angle of the swipe between the values of [-180º,180º]. Angles bellow the 0 degrees value will be negative.

In order to use `OnSwipeDegreeDetected` method you should override de method of the parent class.
```c#
	public override void OnSwipeDegreeDetected (float angle)
	{
		Debug.Log("Degree Angle : " + angle);
	}	
```

#Parameters
You can handle 2 different parameters: 
+ `timePrecision` : after this time the system will check if the gesture travelled the minimum length.
+ `lengthPrecision` : the minimum length the finger must travel in the screen.

*The parameters appear in the unity editor, in the script you are implementing the gesture.*