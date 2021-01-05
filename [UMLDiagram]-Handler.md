![Handler UML](https://github.com/EDEN1109/VRCamera/blob/main/Wiki/Images/DevProcess/UMLDiagrams/VRCamera-Handler.png)

## VRInput
VRInput handles the user's mouse-related input.

## VREyeRaycaster
VREyeRaycaster serves to pass input to objects with VRInteractive classes among objects hit on the Ray.  
It also delivers mouse inputs based on RecicleEnter, Stay, Exit based on Raycast, as well as the mouse input processed by VRInput.

## Reticle
Reticle manages to show the Reticle when user gaze at the object, and to initialize and hide when user stop gazing.  
If user stare at the object for a long time and the Reticle are full, run the object's ReticleFullFilled with the VRInteractive class of the object user is gazing.