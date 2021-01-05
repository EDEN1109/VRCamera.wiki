## Overview
VREyeRaycaster is a class that detects objects by Raycast and runs UnityEvent according to the results. 

## EyeRaycast()
EyeRaycast is a key function of VREyeRaycaster.  

If you are using VR such as Google Cardboard, the focus will change, so change the target point of Ray.  
```cs
Ray ray = new Ray(m_Camera.position, m_Camera.forward);
if (reticle.isVR)
{
   ray = m_Camera.GetComponent<Camera>().ScreenPointToRay(reticle.m_Dots[1].position);
}
```

### If Raycast is hit
If it is an interactive object and it is not a hit object on the previous frame, Show the Reticle and then starts filling.  
It also runs a ReticleEnter event for that object.  

If the object is not interactive, hide the reticle and initialize the amount that has been filled.  

If the current hit object is different from the previous hit object, Run DeactiveLastInteractive.  

Save the currently hit object to lastInteractive in order not to run duplicate ReticleEnter events.  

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

### If Raycast doesn't hit
The previously hit object is DeactiveLastInteractive, hides the reticle from the screen, and initializes the amount that has been filled up to now.  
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
Runs the ReticleExit event for previously hit objects.  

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