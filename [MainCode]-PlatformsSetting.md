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