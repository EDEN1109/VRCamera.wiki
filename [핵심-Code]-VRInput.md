## Overview
VRInput는 마우스 클릭 Event들을 감지하고 실행시키는 기능을 담당하는 class입니다.  

## CheckInput()
### When Press Down
Fire1 버튼(기본설정-마우스 왼쪽 클릭)을 누르는 순간, OnMouseDown에 저장된 행동들을 실행합니다.  

```cs
if (Input.GetButtonDown("Fire1"))
{
      mouseDownPosition = new Vector2(Input.mousePosition.x, Input.mousePosition.y);
            
      if (OnMouseDown != null)
         OnMouseDown.Invoke();
}
```

### When Press Up
Fire1 버튼(기본설정-마우스 왼쪽 클릭)을 떼는 순간, OnMouseUp에 저장된 행동들을 실행합니다.  
그리고 더블 클릭인지 확인하여 더블 클릭이라면, 더블 클릭에 저장된 행동들을 실행하고 lastMouseUpTime을 0으로 초기화합니다.  
만일 더블 클릭이 아니라면 클릭에 저장된 행동들을 실행하고 lastMouseUpTime을 현재 시간으로 설정합니다.  
이를 통해 연속으로 더블 클릭되는 현상을 방지할 수 있습니다.  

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