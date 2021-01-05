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