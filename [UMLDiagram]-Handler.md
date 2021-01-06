![Handler UML](https://github.com/EDEN1109/VRCamera/blob/main/Wiki/Images/DevProcess/UMLDiagrams/VRCamera-Handler.png)

## VRInput
VRInput에서 사용자의 마우스 관련 Input을 처리합니다.  

## VREyeRaycaster
VREyeRaycaster는 Ray에 충돌한 객체 중 **VRInteractive 스크립트를 지닌 객체에게 Input을 전달**하는 역할을 합니다.  
Raycast를 기반으로 한 ReticleEnter, Stay, Exit 뿐만 아니라 **VRInput에서 처리한 마우스 Input을 기반으로 마우스 입력을 전달**하기도 합니다.  

## Reticle
Reticle은 객체를 응시했을 때 Reticle(조준점)이 보여지고, 차오르는 것과 응시를 그만두었을 때 Reticle(조준점)이 초기화되고 사라지는 것을 관리합니다.  
객체를 충분히 오랜 시간 응시하여 Reticle(조준점)이 모두 차올랐을 때, **바라보고 있는 VRInteractive 스크립트를 지닌 객체의 ReticleFullFilled 이벤트를 실행**시킵니다.  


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