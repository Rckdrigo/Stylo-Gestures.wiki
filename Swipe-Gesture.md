#Index
- [Introduction](#introduction)
- [Types of swipe](#swipe)
- [Parameters](#parameters)
- [Using listeners](#using-listeners)
- [Unity events](#unity-events)

#Introduction
The swipe gesture will be detected when the first finger that touched the screen moves a minimum distance in a defined maximum time without separating from the touch screen. 

*This swipe detection can handle continuous swipes without releasing the touch.*

There are two previous steps to start using the swipe gesture detection system:

+ Import the namespace `StyloGestures`.

``` c#
using StyloGestures;
```

+ You must inherit from `SwipeGesture` Don't worry if you need `MonoBehaviour`, `SwipeGesture` already inherits from it.

```c#
public class YourClassName : SwipeGesture{}
```

#Swipe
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

#Using listeners
An other way of using the gesture is using an event listener.
+ First you must include the `StyloGestures` libraries.
```c#
using StyloGestures;
```

+ Then you can create your method.
```c#
		void DoSomething(SwipeDirection swipeDirection, Vector2 direction, 
                                 float degreeAngle, float radianAngle, float radius)
		{
			Debug.Log("Doing something");
		}
```

+ After that you must subscribe to the event wherever you want to start listening, for example the `Start` method.
```c#
		void Start()
		{
			SwipeGesture.OnSwipeEvent += DoSomething;
		}
```

+ Finally, don't forget to unsubscribe the event.
```c#
        void OnDestroy()
        {
            SwipeGesture.OnSwipeEvent -= DoSomething;
        }
```

# Unity events
The easiest method of using the gestures detection is using the Unity Event system.

+ First you need to add the component from the `AddComponent/Stylo Gestures` menu. 

![](http://i.imgur.com/7Ussbc4.png)

+ Then select the component of `SwipeGestureEvent`.

![](http://i.imgur.com/yV1WTkh.png)

+ You add a new listener to the event with the `+` button on the bottom of the component. Here you must select a `GameObject` and choose a public method of all the different components it has. The method will be executed whenever the event is invoked.

![](http://i.imgur.com/PA49gml.png)

+ If you need the `SwipeGestureEvent` attributes, they are available as static.

```c#
	public void TestMethod()
	{
		SwipeDirection swipeDirection = SwipeGestureEvent.actualSwipeDirection;
		Debug.Log("Swipe Direction: " + swipeDirection);
	}
```