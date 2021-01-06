## Overview
Reticle은 객체를 바라봤을 때 보여지는 UI들을 담당하는 class입니다.  

## fillInTime()
fillInTime은 사용자가 상호작용이 가능한 객체를 응시할 때 호출됩니다.  
Reticle(조준점)을 채우기 시작한다는 의미이므로, 지금까지 채워진 양을 초기화하고 채워지고 있다는 의미로 filling의 값을 true로 바꿔줍니다.  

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
stopFilling은 사용자가 객체를 응시하는 것을 멈췄을 때 호출됩니다.  
상호작용하고 있는 객체를 저장한 변수를 null로 설정한 뒤, 지금까지 채워진 양을 0으로 초기화합니다.

> fillInTime과 stopFilling에서 채워진 양을 중복해서 초기화해주는 이유는 프리팹이 같은 클론 객체를 바라보는 경우 차오르는 양이 초기화되지 않는 문제가 발생할 수 있기 때문입니다.  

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
차오르는 양이 1보다 크거나 같아지면 모두 차오른 것이므로 isFilled의 값을 true로 변경하여 바라보고 있는 객체의 ReticleFullFilled 이벤트를 실행시킵니다.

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