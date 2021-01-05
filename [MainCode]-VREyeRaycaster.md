## EyeRaycast
EyeRaycast is a function that detects objects by Raycast and runs UnityEvent according to the results.  

If you are using VR such as Google Cardboard, the focus will change, so change the target point of Ray.  
```cs
Ray ray = new Ray(m_Camera.position, m_Camera.forward);
if (reticle.isVR)
{
   ray = m_Camera.GetComponent<Camera>().ScreenPointToRay(reticle.m_Dots[1].position);
}
```

### If Raycast is hit
If it is an interactive object and it is not a hit object on the previous frame, Show the Reticle and then starts filling.  
It also runs a ReticleEnter event for that object.  

If the object is not interactive, hide the reticle and initialize the amount that has been filled.  

If the current hit object is different from the previous hit object, Run DeactiveLastInteractive.  

Save the currently hit object to lastInteractive in order not to run duplicate ReticleEnter events.  

```cs
if (Physics.Raycast(ray, out hit, rayLength, ~exclusionLayers))
{
   VRInteractive interactible = hit.collider.GetComponent<VRInteractive>();
   currentInteractible = interactible;

   if (interactible && currentInteractible != lastInteractible)
   {
      if(reticle)
      {
         reticle.fillInTime(interactible);
         reticle.Show();
      }
                    
      interactible.ReticleEnter();
   }
   else if(interactible == null)
   {
      if (reticle)
      {
         reticle.stopFilling();
         reticle.Hide();
      }
   }

   if (interactible != lastInteractible)
   {
      DeactiveLastInteractible();
   }

   lastInteractible = interactible;

   if (OnRaycasthit != null)
      OnRaycasthit(hit);
}
```

### If Raycast doesn't hit
The previously hit object is DeactiveLastInteractive, hides the reticle from the screen, and initializes the amount that has been filled up to now.  
```cs
else
{
    DeactiveLastInteractible();
    currentInteractible = null;

    if (reticle)
    {
        reticle.stopFilling();
        reticle.Hide();
    }
}
```

## DeactiveLastInteractive
Runs the ReticleExit event for previously hit objects.  

```cs
private void DeactiveLastInteractible()
{
    if (lastInteractible == null)
        return;

    lastInteractible.ReticleExit();
    lastInteractible = null;
}
```