#Index
- [Introduction](#introduction)
- [Types of swipe] (#types-of-swipe)
- Using the prefabs
- Modifying the parameters of detection

#Introduction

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
+ [Raw](#raw)
+ [Normalized](#normalized)
+ [Radian Angle](#radian-angle)
+ [Degree Angle](##degree-angle)

In the editor, looking at the inspector you can select from a list of swipe info type. You can only work with one type of swipe per instance of the script.

![](http://imgur.com/2HYk0Wu)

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
***

###Raw

***

###Normalized

***

###Radian Angle

***

###Degree Angle