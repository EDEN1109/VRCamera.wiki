Interactive item and UI do not differ in script.
But use different scripts that override the same parent to separate the two objects from each other.

You can modify each script to give the difference between objects.

> The item or UI must have a collider with IsTrigger false.
> If the item or UI doesn't have a collider, you can't add a script.

1. Add VRInteractiveItem or VRInteractiveUI script to your items.
 
 ![Script locate](https://drive.google.com/uc?export=download&id=1u6SdHlEAq_qcdmN3tXMHAsdIzub1G6XO) ![Script locate](https://drive.google.com/uc?export=download&id=1ei8FFNrWoT2j5_eM4KMc5Qn8XGfTVe07)
 
2. Create or Add Events to the appropriate UnityEvents(OnReticleEnter, OnReticleStay, etc).

<img src = "https://drive.google.com/uc?export=download&id=19I2FvB_XSB2OqH2XtPhOHRmQN5Zihgkf" width="40%"> <img src = "https://drive.google.com/uc?export=download&id=1nwVtUebbHDk5x3LsNfxGSyPdU0EyAsIr" width="40%">