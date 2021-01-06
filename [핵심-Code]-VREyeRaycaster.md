## Overview
VREyeRaycaster는 Raycast를 통해 객체를 감지하고 결과에 따라 Event를 실행시키는 기능을 담당하는 class입니다.  

## EyeRaycast()
EyeRaycast는 VREyeRaycaster class의 핵심 함수입니다.  

GoogleCardboard 등 VR을 사용중이라면 초점이 달라지므로 Ray의 Reticle(조준점)의 위치를 변경시킵니다.  
```cs
Ray ray = new Ray(m_Camera.position, m_Camera.forward);
if (reticle.isVR)
{
   ray = m_Camera.GetComponent<Camera>().ScreenPointToRay(reticle.m_Dots[1].position);
}
```

### Raycast가 충돌을 감지했을 때,
상호작용이 가능한 객체이고 이전 프레임에 충돌했던 객체가 아니라면 Reticle(조준점)을 화면에 표시한 다음 차오르기 시작합니다.  
또한 해당 객체의 ReticleEnter 이벤트를 실행시킵니다.  

만일 상호작용이 불가능한 객체라면 Reticle(조준점)을 화면에서 숨긴 다음 지금까지 채운 양을 초기화합니다.  
	
현재 충돌한 객체가 이전에 충돌한 객체와 다르다면, 이전에 충돌한 객체를 DeactiveLastInteractible시킵니다.  

중복되서 ReticleEnter 이벤트를 실행시키지 않기 위해 현재 충돌한 객체를 lastInteractible에 저장합니다.  

```cs
if (Physics.Raycast(ray, out hit, rayLength, ~exclusionLayers))
{
   VRInteractive interactible = hit.collider.GetComponent<VRInteractive>();
   currentInteractible = interactible;

   if (interactible && currentInteractible != lastInteractible)
   {
      if(reticle)
      {
         reticle.fillInTime(interactible);
         reticle.Show();
      }
                    
      interactible.ReticleEnter();
   }
   else if(interactible == null)
   {
      if (reticle)
      {
         reticle.stopFilling();
         reticle.Hide();
      }
   }

   if (interactible != lastInteractible)
   {
      DeactiveLastInteractible();
   }

   lastInteractible = interactible;

   if (OnRaycasthit != null)
      OnRaycasthit(hit);
}
```

### Raycast가 충돌을 감지하지 못 했을 때,
이전에 충돌한 객체를 DeactiveLastInteractible시키고 Reticle(조준점)을 화면에서 숨긴 다음 지금까지 채운 양을 초기화합니다.  

```cs
else
{
    DeactiveLastInteractible();
    currentInteractible = null;

    if (reticle)
    {
        reticle.stopFilling();
        reticle.Hide();
    }
}
```

## DeactiveLastInteractive()
이전에 충돌한 객체의 ReticleExit 이벤트를 실행시킵니다.    

```cs
private void DeactiveLastInteractible()
{
    if (lastInteractible == null)
        return;

    lastInteractible.ReticleExit();
    lastInteractible = null;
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