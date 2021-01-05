## PlatformsSetting
The parent class has a variable declared in common that the child classes will use to move the screen.  

```cs
[SerializeField] protected Transform player;
[SerializeField] protected Transform centerCamera;
protected float xAngle;
protected float yAngle;
```

## GyroPlatformsSetting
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

### TabletSetting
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

### VRSetting

GyroPlatformsSetting is override, and there is no change.

## MousePlatformsSetting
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

### UnityEditorSetting
MousePlatformsSetting has been override and an additional code is written to control the location with the keyboard.  
KeyCode was used to operate with the same key without being affected by the Unity setting.  
Time.smoothDeltaTime was used to avoid the problem of different result according to the specifications that might occur when Time.deltaTime was used.  
  
```cs
if (Input.GetKey(KeyCode.W))
{
   player.Translate(Vector3.forward * Time.smoothDeltaTime * moveSpeed);
}
```

### PCSetting
MousePlatformsSetting is override, and there is no change.