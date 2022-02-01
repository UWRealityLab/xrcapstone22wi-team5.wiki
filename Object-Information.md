Upon hovering on an object, its information will be shown on the canvas. To give an object this property, follow these steps:

1. Add the "GetInfo" script to the object
2. Add the "Text (TMP)" object (from the canvas this is being written on) to the "text" field of the "GetInfo" script
3. If the object does not have an "XR Grab/Simple Interactable" component, add a new "XR Simple Interactable" component
4. Under the "Interactable Events" section, add a new item to "Hover Entered" list. Set the object to the object the "GetInfo" script is in, and set the function to "GetInfo.UpdateTextInfo".

Notes: the object needs to have a collider, adding this to the prefab will make it a lot easier to make multiple copies of the object.