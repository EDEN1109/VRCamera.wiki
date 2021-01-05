## Update
The update has been declared virtual so that the child objects override this class can perform common functions and make additional changes to the class.  
Run a mouse click events automatically if the clickable object gazes for more than a certain amount of time without clicking.  
It runs ReticleStay repeatedly while the object is gazing.  

```cs
virtual protected void Update()
{
   if (canMouseClick && isOver && !clicked)
   {
      clickTimerState += Time.deltaTime;
      if (clickTimerState >= autoClickTime)
      {
         MouseClick();
      }
   }

   if(isOver)
   {
      ReticleStay();
   }
}
```

## Event System
The functions such as ReticleEnter and ReticleStay are all about running Invoke after changing the bool-type variables to suit the current state.  
VREyeRaycaster determines which functions will be executed based on the input.

```cs
public void ReticleEnter()
{
   isOver = true;

   if (OnReticleEnter != null)
      OnReticleEnter.Invoke();
}
```