There is two way.

## **First**, Change platform before running
1. Click on "Player" in the scene.
2. Change Platforms in "PlaygroundManager" script.

![Select Platform](https://github.com/EDEN1109/VRCamera/blob/main/Wiki/Images/How-to-Use/selectPlatforms.png)

## **Second**, Change platform while running
1. Find "SwitchPlatforms" script.

![Script locate](https://github.com/EDEN1109/VRCamera/blob/main/Wiki/Images/How-to-Use/SwitchPlatformLocate.png)

2. Add "SwitchPlatforms" script to anything you want.
3. Set "PlaygroundManager" of "SwitchPlatforms" script to the "Player"'s "PlaygroundManager".

![Set PlaygroundManager](https://github.com/EDEN1109/VRCamera/blob/main/Wiki/Images/How-to-Use/setSwitchPlatforms.png)

4. Add "VRInteractiveItem" or "VRInteractiveUI" script to Item or UI.
5. Add Events to the appropriate UnityEvents(OnReticleEnter, OnReticleStay, etc).
6. Set the object of the event to the object with the "SwitchPlatforms" script added.

![Set Object](https://github.com/EDEN1109/VRCamera/blob/main/Wiki/Images/How-to-Use/setObjects.png)

7. Set the event to one of the OnClick Events in the "SwitchPlatforms" script.

![Set Event](https://github.com/EDEN1109/VRCamera/blob/main/Wiki/Images/How-to-Use/setInteractiveUIOnClick.png)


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