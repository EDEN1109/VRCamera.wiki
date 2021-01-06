## Overview
PlaygroundManager is a class that manages platform statues and main camera, various settings for the camera.  
Prefab of platforms and Transform of players are pre-assigned before running through SerializeField for optimization.

## SwitchPlatform(Platforms switchPlatform)
Delete the existing (PlatformName)Setting script to create the entered platform's (PlatformName)Setting script.  
Call SetPlaySetting to change the value of the current platform to the changed platform, It run (PlatformName)Set Function.  
```cs
public void SwitchPlatform(Platforms switchPlatform)
{
   if (currentPlatform != switchPlatform)
   {
      Destroy(m_Camera);

      switch (platforms)
      {
         case Platforms.None:
            break;
         case Platforms.UnityEditor:
            Destroy(player.gameObject.GetComponent<UnityEditorSetting>());
            break;
         case Platforms.PC:
            Destroy(player.gameObject.GetComponent<PCSetting>());
            break;
         case Platforms.VR:
            Destroy(player.gameObject.GetComponent<VRSetting>());
            break;
         case Platforms.Tablet:
            Destroy(player.gameObject.GetComponent<TabletSetting>());
            break;
      }

      platforms = switchPlatform;
      SetPlaySetting();
   }
}
```

## (PlatformName)Set()
(PlatformName)Set Function creates a camera for the platform, and changes it to a child of the "Player" object.  

And add the (PlatformName)Setting script to the Player object.

```cs
private void UnityEditorSet()
{
   currentPlatform = Platforms.UnityEditor;
   m_Camera = Instantiate(UnitySettingPrefab, player);
   m_Camera.transform.parent = player;
   player.gameObject.AddComponent<UnityEditorSetting>();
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