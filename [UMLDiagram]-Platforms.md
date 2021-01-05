![Platforms UML](https://github.com/EDEN1109/VRCamera/blob/main/Wiki/Images/DevProcess/UMLDiagrams/VRCamera-Platforms.png)

## PlatformsSetting
PlatformsSetting defines the variables used to operate the platforms.  
- **GyroPlatformsSetting**, override from PlatformsSetting, controls the user's view based on a GyroPlatformsSetting.  
   - For **TabletSetting** here, additional touch controls the view.  
- **MousePlatformsSetting**, override from PlatformsSetting, controls the user's view based on the mouse and hides the mouse pointer on the screen.
   - Additionally, **UnityEditorSetting** allows user to control the "Player" location through WASD.

## PlaygroundManager
PlaygroundManager changes the camera prefab depending on the platform and sets the environment.

## SwitchPlatforms
SwitchPlatforms changes the platform to the selected platform.  
If a platform change is entered, call PlaygroundManager to change the platform.