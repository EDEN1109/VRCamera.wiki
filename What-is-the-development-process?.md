## Overview
This section describes the most important parts of development and the flow of code.  

## Intuitive
Four team members and more than 20 VR contents had to be ported to various platforms (Tablet, Mobile, Google Cardboard, PC, Web, etc.) in a short period of time (Only one week), they needed tools to understand not only developers but also designers.  

So we made most of the functions controllable through UnityEvents or UnityEditor.  

![Example](https://github.com/EDEN1109/VRCamera/blob/main/Wiki/Images/How-to-Use/exmapleUnityEvents.png)

## Universally Available And Expandable Software
We did not know what functions would be required for each content, so it had to be **universally available** and **expandable** was also an important factor.

I worked hard to define the relationship between classes, as the **interaction between classes was essentially concise** for good expandability.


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