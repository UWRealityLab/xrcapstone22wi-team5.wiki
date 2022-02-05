Upon hovering on an object, its information will be shown on the canvas. To give an object this property, follow these steps:

1. The LeftHand Controller (child of XR Origin) should have the Canvas prefab as a child
2. Add the GetInfo script to an object to get its information

Notes: the object needs to have a collider and an XRBaseInteractable component (XRGrabInteractable, XRSimpleInteractable), adding the GetInfo script to the prefab will make it a lot easier to make multiple copies of the object.