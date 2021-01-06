## PlatformsSetting class
부모 클래스에는 자식 클래스들이 화면을 움직이는데 공통으로 사용할 변수가 선언되어 있습니다.  

```cs
[SerializeField] protected Transform player;
[SerializeField] protected Transform centerCamera;
protected float xAngle;
protected float yAngle;
```

## GyroPlatformsSetting class
PlatformsSetting를 상속받았으며, Gyro 센서를 통해 화면을 회전하는 기능이 추가되었습니다.  
Gyro Input을 받아들여 xAngle와 yAngle의 값을 변경한 뒤 player의 회전각에 반영합니다.  

```cs
override protected void Update()
{
   base.Update();

   GyroRotate();

   player.rotation = Quaternion.Euler(0, xAngle, 0);
   centerCamera.localRotation = Quaternion.Euler(-yAngle, 0, 0);
}

override protected void Init()
{
   base.Init();

   xAngle = player.transform.rotation.eulerAngles.x;
   yAngle = centerCamera.transform.rotation.eulerAngles.y;
   
   Input.gyro.enabled = true;
}

protected void GyroRotate()
{
   xAngle += -Input.gyro.rotationRateUnbiased.y;
   yAngle += Input.gyro.rotationRateUnbiased.x;
}
```

### TabletSetting class
GyroPlatformsSetting를 상속받았으며, 따라서 xAngle와 yAngle의 값을 변경하면 자동으로 적용되어 화면이 회전합니다.  
터치로 화면을 조종하는 기능이 추가되었으며, 처음 터치하는 순간의 position 값과 움직인 후의 position 값을 통해 xAngle와 yAngle의 값을 계산합니다.  
touchMoveSpeed를 통해 화면 움직임 속도를 조절할 수 있습니다.  

```cs
private void TouchRotate()
{
   if (Input.touchCount > 0)
   {
      if (Input.GetTouch(0).phase == TouchPhase.Began)
      {
         FirstPoint = Input.GetTouch(0).position;
         xAngleTemp = xAngle;
         yAngleTemp = yAngle;
      }
      if (Input.GetTouch(0).phase == TouchPhase.Moved)
      {
         SecondPoint = Input.GetTouch(0).position;
         xAngle = xAngleTemp + ((SecondPoint.x - FirstPoint.x) * 180 / Screen.width) * touchMoveSpeed;
         yAngle = yAngleTemp + ((SecondPoint.y - FirstPoint.y) * 90 / Screen.height) * touchMoveSpeed;
      }
   }
}
```

### VRSetting class

GyroPlatformsSetting를 상속받았으며, 변경사항이 없습니다.  

## MousePlatformsSetting class
PlatformsSetting를 상속받았으며, 마우스를 통해 화면을 회전하는 코드와 마우스 커서를 숨기는 기능이 추가되었습니다.  
마우스 Input을 받아들여 xAngle와 yAngle의 값을 변경한 뒤 player의 회전각에 반영합니다.  
  
```cs
override protected void Update()
{
   base.Update();

   MouseRotate();
   CursorLockSetting();

   centerCamera.localRotation = Quaternion.Euler(-yAngle, 0, 0);
   player.rotation = Quaternion.Euler(0, xAngle, 0);
}

override protected void Init()
{
   base.Init();

   Cursor.lockState = CursorLockMode.Locked;
   Cursor.visible = false;
}

protected void MouseRotate()
{
   xAngle += Input.GetAxis("Mouse X") * Time.smoothDeltaTime * rotSpeed;
   yAngle += Input.GetAxis("Mouse Y") * Time.smoothDeltaTime * rotSpeed;
}
```

### UnityEditorSetting class
MousePlatformsSetting을 상속받았으며, 키보드로 위치를 조종하는 기능이 추가되었습니다.  
Unity의 설정 값에 영향을 받지 않고 동일한 키로 작동하기 위해 KeyCode를 사용하였습니다.  
Time.smoothDeltaTime을 사용하여 Time.deltaTime을 사용했을 때 일어날 수 있는 **사양에 따라 결과 값이 상이해지는 문제**를 방지했습니다.  
  
```cs
if (Input.GetKey(KeyCode.W))
{
   player.Translate(Vector3.forward * Time.smoothDeltaTime * moveSpeed);
}
```

### PCSetting class
MousePlatformsSetting를 상속받았으며, 변경사항이 없습니다.  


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