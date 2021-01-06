![Platforms UML](https://github.com/EDEN1109/VRCamera/blob/main/Wiki/Images/DevProcess/UMLDiagrams/VRCamera-Platforms.png)

## PlatformsSetting
PlatformsSetting은 플랫폼들이 각자 조작을 정의하는데 쓰이는 변수들을 정의합니다.  
- PlatformsSetting을 상속받은 **GyroPlatformsSetting**은 기본적으로 Gyro센서를 통해 시야를 조작합니다.  
   - **TabletSetting**의 경우 추가적으로 터치를 통해 시야를 조작 가능합니다.  
- PlatformsSetting을 상속받은 **MousePlatformsSetting**은 기본적으로 마우스의 움직임을 통해 시야를 조작하고 마우스 포인터를 화면에서 숨깁니다.  
   - **UnityEditorSetting**의 경우 추가적으로 WASD를 통해 유저의 위치를 조작 가능합니다.  

## PlaygroundManager
PlaygroundManager는 플랫폼에 맞게 카메라 프리팹을 변경하고 환경을 설정합니다.  

## SwitchPlatforms
SwitchPlatforms는 선택된 플랫폼으로 플랫폼을 변경합니다.  
플랫폼 변경이 입력된 경우, **PlaygroundManager를 호출**하여 플랫폼을 변경합니다.

***
> Content
- [**홈**](https://github.com/EDEN1109/VRCamera/wiki/홈)
- **사용 방법**
	- [카메라 세팅](https://github.com/EDEN1109/VRCamera/wiki/%EC%B9%B4%EB%A9%94%EB%9D%BC-%EC%84%B8%ED%8C%85)
	- [OnReticleEnter 등 이벤트 설명](https://github.com/EDEN1109/VRCamera/wiki/OnReticleEnter-%EB%93%B1-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%84%A4%EB%AA%85)
	- [Interactive Item 혹은 UI 클래스 사용법](https://github.com/EDEN1109/VRCamera/wiki/Interactive-Item-%ED%98%B9%EC%9D%80-UI-%ED%81%B4%EB%9E%98%EC%8A%A4-%EC%82%AC%EC%9A%A9%EB%B2%95)
	- [플랫폼 변경 방법](https://github.com/EDEN1109/VRCamera/wiki/플랫폼-변경-방법)
	- [쉽게 변경 가능한 옵션들](https://github.com/EDEN1109/VRCamera/wiki/%EC%89%BD%EA%B2%8C-%EB%B3%80%EA%B2%BD-%EA%B0%80%EB%8A%A5%ED%95%9C-%EC%98%B5%EC%85%98%EB%93%A4)
- [**개발 과정**](https://github.com/EDEN1109/VRCamera/wiki/%EA%B0%9C%EB%B0%9C-%EA%B3%BC%EC%A0%95)
   - [Namespace 선정 기준](https://github.com/EDEN1109/VRCamera/wiki/Namespace-%EC%84%A0%EC%A0%95-%EA%B8%B0%EC%A4%80)
   - UML 다이어그램
      - [Camera](https://github.com/EDEN1109/VRCamera/wiki/%5BUML%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8%5D-Camera)
      - [Handler](https://github.com/EDEN1109/VRCamera/wiki/%5BUML%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8%5D-Handler)
      - [Interaction](https://github.com/EDEN1109/VRCamera/wiki/%5BUML%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8%5D-Interaction)
      - [Platforms](https://github.com/EDEN1109/VRCamera/wiki/%5BUML%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8%5D-Platforms)
   - 핵심 Codes
      - [PlaygroundManager](https://github.com/EDEN1109/VRCamera/wiki/%5B%ED%95%B5%EC%8B%AC-Code%5D-PlaygroundManager)
      - [PlatformsSetting](https://github.com/EDEN1109/VRCamera/wiki/%5B%ED%95%B5%EC%8B%AC-Code%5D-PlatformsSetting)
      - [Reticle](https://github.com/EDEN1109/VRCamera/wiki/%5B%ED%95%B5%EC%8B%AC-Code%5D-Reticle)
      - [VREyeRaycaster](https://github.com/EDEN1109/VRCamera/wiki/%5B%ED%95%B5%EC%8B%AC-Code%5D-VREyeRaycaster)
      - [VRInput](https://github.com/EDEN1109/VRCamera/wiki/%5B%ED%95%B5%EC%8B%AC-Code%5D-VRInput)
      - [VRInteractive](https://github.com/EDEN1109/VRCamera/wiki/%5B%ED%95%B5%EC%8B%AC-Code%5D-VRInteractive)