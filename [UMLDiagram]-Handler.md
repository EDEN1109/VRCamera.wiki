![Handler UML](https://github.com/EDEN1109/VRCamera/blob/main/Wiki/Images/DevProcess/UMLDiagrams/VRCamera-Handler.png)

## VRInput
VRInput handles the user's mouse-related input.

## VREyeRaycaster
VREyeRaycaster serves to pass input to objects with VR Interactive classes among objects hit on the Ray.
It also delivers mouse inputs based on RecicleEnter, Stay, Exit based on Raycast, as well as the mouse input processed by VR Input.

## Reticle
Reticle manages to show the Reticle when player gaze at the object, and to initialize and hide when player stop gazing.
If player stare at the object for a long time and the Reticle are full, run the object's ReticleFullFilled with the VRInteractive class of the object player is gazing.