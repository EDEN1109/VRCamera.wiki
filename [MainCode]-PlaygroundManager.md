Prefab of platforms and Transform of players are pre-assigned before running through SerializeField for optimization.

```{.cs}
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
Delete the existing platform's Setting Code to create the entered platform.  

```{.cs}
        private void UnityEditorSet()
        {
            currentPlatform = Platforms.UnityEditor;
            m_Camera = Instantiate(UnitySettingPrefab, player);
            m_Camera.transform.parent = player;
            player.gameObject.AddComponent<UnityEditorSetting>();
        }
```

Call SetPlaySetting to change the value of the current platform to the changed platform, create a camera for the platform, and change it to a child of the "Player" object.  
Add the platform setting code to the Player object.