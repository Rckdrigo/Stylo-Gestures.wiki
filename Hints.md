Here are some mad skills you can use to improve your experience with Stylo Gestures:


+ If you are a rookie coder, use the gesture events, it's easier.
+ If you want to use the FixedUpdate in the same script you are calling one of the gestures, you must override it and call the base method.
```c#
		public override void FixedUpdate ()
		{
			base.FixedUpdate ();
		}
```
*Remember doing this. If you don't call the base method, the gesture detection may not work.*
+ Use one gesture detection per script. Keep it simple. 
+ Create the gesture events from the menu *Create > Stylo Gestures*
+ The code is open. You are available to extend and to improve it. If you do it, please share it with me.
  