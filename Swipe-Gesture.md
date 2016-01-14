#Index
- [Introduction](#introduction)
- [Types of swipe](#types-of-swipe)
- [Using the prefabs](#using-the-prefabs)
- Modifying the parameters of detection

#Introduction

The swipe gesture will be detected when the first finger that touched the screen moves a minimum distance in a defined maximum time without separating from the touch screen. 

**This swipe detection can handle continuous swipes without releasing the touch.*

There are two previous requeriments to start using the swipe gesture detection system:

1. Import the namespace `StyloGesture`.

``` c#
using StyloGestures;
```

2. You must inherit from `SwipeGesture` Don't worry if you need `MonoBehaviour`, `SwipeGesture` already inherits from it.

```c#
public class YourClassName : SwipeGesture{}
```
 
#Types of swipe

In Stylo Gestures you have several types swipe interpretations:

+ [Simple](#simple)
+ [Raw Vector](#raw-vector)
+ [Normalized Vector](#normalized-vector)
+ [Radian Angle](#radian-angle)
+ [Degree Angle](#degree-angle)

> In the editor, looking at the inspector you can select from a list of swipe info type. You can only work with one type of swipe per instance of the script.

![](http://i.imgur.com/MvPeSUV.png)

###Simple
The simple mode gives us the detected swipe as one of these four options:

* `SwipeDirection.Up`
* `SwipeDirection.Down`
* `SwipeDirection.Left`
* `SwipeDirection.Right`

In order to use `OnSwipeDetectedSimple` method you should override de method of the parent class.
```c#
	public override void OnSwipeDetectedSimple (SwipeDirection direction)
	{
		Debug.Log("Simple direction " + direction);
	}
```
###Raw Vector
The raw vector mode gives us the vector of 2 dimensions that is created by the difference both in x and y of the first and last positions of the swipe. 

In order to use `OnSwipeDetectedRaw` method you should override de method of the parent class.
```c#
	public override void OnSwipeDetectedRaw (Vector2 direction)
	{
		Debug.Log("Raw direction " + direction);	
	}	
```
###Normalized vector
The normalized vector mode gives us the vector of 2 dimensions resulting from the normalizing of the raw direction vector. This means the magnitude will always be 1.

In order to use `OnSwipeDetectedNormalized` method you should override de method of the parent class.
```c#
	public override void OnSwipeDetectedNormalized (Vector2 direction)
	{
		Debug.Log("Normalized direction " + direction);	
	}	
```
###Radian Angle
The radian angle mode gives us the angle of the swipe between the values of [-π,π]. Angles bellow the 0 radians value will be negative. Remember that 2π represents a complete round of the circumference.

In order to use `OnSwipeDetectedRadian` method you should override de method of the parent class.
```c#
	public override void OnSwipeDetectedRadian (float angle)
	{
		Debug.Log("Radian Angle : " + angle);
	}	
```
###Degree Angle

The radian angle mode gives us the angle of the swipe between the values of [-180º,180º]. Angles bellow the 0 degrees value will be negative.

In order to use `OnSwipeDetectedDegree` method you should override de method of the parent class.
```c#
	public override void OnSwipeDetectedDegree (float angle)
	{
		Debug.Log("Degree Angle : " + angle);
	}	
```

#Using the prefabs