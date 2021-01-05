## Overview
The VRInput class detects and runs mouse click events. 

## CheckInput()
### When Press Down
As soon as you Press down the Fire1 button (left-click), run actions stored in OnMouseDown.  

```cs
if (Input.GetButtonDown("Fire1"))
{
      mouseDownPosition = new Vector2(Input.mousePosition.x, Input.mousePosition.y);
            
      if (OnMouseDown != null)
         OnMouseDown.Invoke();
}
```

### When Press Up
As soon as you Press up the Fire1 button (left-click), run actions stored in OnMouseUp.  
And make sure it's double-click and if it's double-click, run the actions stored in OnMouseDoubleClick and reset lastMouseUpTime to zero.  
If not double-click, run the actions stored in OnMouseClick and set lastMouseUpTime to the current time.  
This prevents successive double-clicks.  

```cs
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
```


***
> Content
- [**Home**](https://github.com/EDEN1109/VRCamera/wiki)
- **How to Use?**
	- [How to Set up a Camera?](https://github.com/EDEN1109/VRCamera/wiki/How-to-Set-up-a-Camera%3F)
	- [What is mean of OnReticleEnter, OnReticleStay, etc?](https://github.com/EDEN1109/VRCamera/wiki/What-is-mean-of-OnReticleEnter,-OnReticleStay,-etc%3F)
	- [How to Set up an Interactive Item or UI?](https://github.com/EDEN1109/VRCamera/wiki/How-to-Set-up-an-Interactive-Item-or-UI%3F)
	- [How to Change the Platform?](https://github.com/EDEN1109/VRCamera/wiki/How-to-Change-the-Platform%3F)
	- [Easily changeable options](https://github.com/EDEN1109/VRCamera/wiki/Easily-changeable-options)
- [**What is the development process?**](https://github.com/EDEN1109/VRCamera/wiki/What-is-the-development-process%3F)
   - [Namespace selection criteria](https://github.com/EDEN1109/VRCamera/wiki/Namespace-selection-criteria)
   - UML Diagram
      - [Camera](https://github.com/EDEN1109/VRCamera/wiki/%5BUMLDiagram%5D-Camera)
      - [Handler](https://github.com/EDEN1109/VRCamera/wiki/%5BUMLDiagram%5D-Handler)
      - [Interaction](https://github.com/EDEN1109/VRCamera/wiki/%5BUMLDiagram%5D-Interaction)
      - [Platforms](https://github.com/EDEN1109/VRCamera/wiki/%5BUMLDiagram%5D-Platforms)
   - Main Codes
      - [PlaygroundManager](https://github.com/EDEN1109/VRCamera/wiki/%5BMainCode%5D-PlaygroundManager)
      - [PlatformsSetting](https://github.com/EDEN1109/VRCamera/wiki/%5BMainCode%5D-PlatformsSetting)
      - [Reticle](https://github.com/EDEN1109/VRCamera/wiki/%5BMainCode%5D-Reticle)
      - [VREyeRaycaster](https://github.com/EDEN1109/VRCamera/wiki/%5BMainCode%5D-VREyeRaycaster)
      - [VRInput](https://github.com/EDEN1109/VRCamera/wiki/%5BMainCode%5D-VRInput)
      - [VRInteractive](https://github.com/EDEN1109/VRCamera/wiki/%5BMainCode%5D-VRInteractive)