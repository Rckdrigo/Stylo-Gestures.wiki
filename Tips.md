Here are some mad skills you can use to improve your experience with Stylo Gestures.

+ If you want to use the FixedUpdate in the same script you are calling one of the gestures, you must override it and call the base method.

```c#
public override void FixedUpdate()
{
   base.FixedUpdate();
}
```