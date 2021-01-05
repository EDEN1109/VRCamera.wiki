## Overview
The Reticle class manages UIs that shows gazing time to interact with objects

## fillInTime()
fillInTime is called when a user looks at an interactive object.  
Initialize the amount that has been filled and change filling to true to indicate that it is being filled.  

```cs
public void fillInTime(VRInteractive interactive)
{
   for (int i = 0; i < m_Images.Length; i++)
   {
      m_Images[i].fillAmount = 0;
   }
   isFilled = false;
   filling = true;
   this.interactive = interactive;
}
```

## stopFilling()
stopFilling is called when a user stops gazing at an object.  
Set the interaction object to null and initialize the filled amount to zero.  

> The reason why fillInTime and stopFilling duplicate initialize the filled amount is that looking at the same clone object can cause problems where the filled amount is not initialized.  

```cs
public void stopFilling()
{
   filling = false;
   isFilled = false;
   interactive = null;
   for (int i = 0; i < m_Images.Length; i++)
   {
      m_Images[i].fillAmount = 0;
   }
}
```

## Update()
If the rising amount is greater than or equal to 1, change isFilled to true to run the reticleFullFilled function of the object being gazed.

```cs
private void Update()
{
   if (filling)
   {
      for (int i = 0; i < m_Images.Length; i++)
      {
         m_Images[i].fillAmount += Time.deltaTime / timeToFilled;

         if (m_Images[i].fillAmount >= 1f)
         {
            m_Images[i].fillAmount = 0f;
            isFilled = true;
         }
      }
      if (isFilled)
      {
         interactive.ReticleFullFilled();
         filling = false;
      }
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