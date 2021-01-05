Prefab of platforms and Transform of players are pre-assigned before running through SerializeField for optimization.

## SwitchPlatform
Delete the existing platform's Setting Code to create the entered platform.  
Call SetPlaySetting to change the value of the current platform to the changed platform, It run (PlatformName)Set Function.  
```cs
public void SwitchPlatform(Platforms switchPlatform)
{
   if (currentPlatform != switchPlatform)
   {
      Destroy(m_Camera);

      switch (platforms)
      {
         case Platforms.None:
            break;
         case Platforms.UnityEditor:
            Destroy(player.gameObject.GetComponent<UnityEditorSetting>());
            break;
         case Platforms.PC:
            Destroy(player.gameObject.GetComponent<PCSetting>());
            break;
         case Platforms.VR:
            Destroy(player.gameObject.GetComponent<VRSetting>());
            break;
         case Platforms.Tablet:
            Destroy(player.gameObject.GetComponent<TabletSetting>());
            break;
      }

      platforms = switchPlatform;
      SetPlaySetting();
   }
}
```

## (PlatformName)Set
(PlatformName)Set Function creates a camera for the platform, and changes it to a child of the "Player" object.  

And add the platform setting code to the Player object.

```cs
private void UnityEditorSet()
{
   currentPlatform = Platforms.UnityEditor;
   m_Camera = Instantiate(UnitySettingPrefab, player);
   m_Camera.transform.parent = player;
   player.gameObject.AddComponent<UnityEditorSetting>();
}
```