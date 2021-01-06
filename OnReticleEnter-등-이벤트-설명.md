### OnReticleEnter
- 중앙의 Reticle(초점)이 오브젝트의 Collider에 닿았을 때 실행됩니다.
### OnReticleStay
- 중앙의 Reticle(초점)이 오브젝트의 Collider에 머무르고 있을 때 실행됩니다.
### OnReticleExit
- 중앙의 Reticle(초점)이 오브젝트의 Collider에서 벗어났을 때 실행됩니다.
### OnReticleFullFilled
- 중앙의 Reticle(초점)이 오브젝트의 Collider에 머무르며, 모두 차올랐을 때 실행됩니다.
> 마우스 옵션은 PC와 Unity Editor 상태에서만 사용 가능합니다.
> "Player"에 적용되는 마우스 옵션과 오브젝트에 적용되는 마우스 옵션으로, 2가지 종류의 마우스 옵션이 있습니다.
> 
> 괄호 안의 내용은 오브젝트에 적용되는 마우스 옵션의 경우입니다.
### OnMouseClick
- (오브젝트를 바라본 상태로)마우스를 한 번 클릭했을 때 실행됩니다.
### OnMouseDoubleClick
- (오브젝트를 바라본 상태로)마우스를 연속으로 두 번 클릭했을 때 실행됩니다.
### OnMouseUp
- (오브젝트를 바라본 상태로)마우스를 클릭한 순간 실행됩니다.
### OnMouseDown
- (오브젝트를 바라본 상태로)마우스를 떼는 순간 실행됩니다.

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