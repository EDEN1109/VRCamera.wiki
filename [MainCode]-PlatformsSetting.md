## PlatformsSetting class
The parent class has a variable declared in common that the child classes will use to move the screen.  

```cs
[SerializeField] protected Transform player;
[SerializeField] protected Transform centerCamera;
protected float xAngle;
protected float yAngle;
```

## GyroPlatformsSetting class
PlatformsSetting has been override, and additional codes have been written to rotate the screen through the gyro sensor.  
Accept the gyro input, change the xAngle and yAngle values, and reflect them in the player's rotate.  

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
GyroPlatformsSetting has been override, so if you change the values of xAngle and yAngle, it is automatically applied and the screen is rotated.  
The screen control was added with touch, and the position values of xAngle and yAngle were calculated from the position values of the first touch and the position values after movement.  
touchMoveSpeed lets you control the speed of screen movement.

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

GyroPlatformsSetting is override, and there is no change.

## MousePlatformsSetting class
PlatformsSetting was override, and additional codes were written to rotate the screen through the mouse and to hide the mouse cursor.  
Accept the mouse input, change the values of xAngle and yAngle, and reflect them in the player's rotate.  
  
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
MousePlatformsSetting has been override and an additional code is written to control the location with the keyboard.  
KeyCode was used to operate with the same key without being affected by the Unity setting.  
Time.smoothDeltaTime was used to avoid the problem of **different result according to the specifications** that might occur when Time.deltaTime was used.  
  
```cs
if (Input.GetKey(KeyCode.W))
{
   player.Translate(Vector3.forward * Time.smoothDeltaTime * moveSpeed);
}
```

### PCSetting class
MousePlatformsSetting is override, and there is no change.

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