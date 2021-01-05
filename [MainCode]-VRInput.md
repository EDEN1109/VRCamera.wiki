```cs
private void CheckInput()
{       
   if (Input.GetButtonDown("Fire1"))
   {
      mouseDownPosition = new Vector2(Input.mousePosition.x, Input.mousePosition.y);
            
      if (OnMouseDown != null)
         OnMouseDown.Invoke();
   }

   if(Input.GetButtonUp ("Fire1"))
   {
      mouseUpPosition = new Vector2(Input.mousePosition.x, Input.mousePosition.y);

      if (OnMouseUp != null)
         OnMouseUp.Invoke();

      if (Time.time - lastMouseUpTime < doubleClickTime)
      {
         if (OnMouseDoubleClick != null)
            OnMouseDoubleClick.Invoke();
         lastMouseUpTime = 0;
      }
      else
      {
         if (OnMouseClick != null)
            OnMouseClick.Invoke();
      }
   }

   if (Input.GetButtonDown("Cancel"))
   {
      if (OnCancel != null)
         OnCancel.Invoke();
      lastMouseUpTime = Time.time;
   }
}
```
As soon as you push down the Fire1 button (left-click), run actions stored in OnMouseDown.  

As soon as you push up the Fire1 button (left-click), run actions stored in OnMouseUp.  
And make sure it's double-click and if it's double-click, run the actions stored in OnMouseDoubleClick and reset lastMouseUpTime to zero.  
If not double-click, run the actions stored in OnMouseClick and set lastMouseUpTime to the current time.  
This prevents successive double-clicks.  