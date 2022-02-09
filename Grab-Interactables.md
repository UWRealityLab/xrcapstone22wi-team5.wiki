When making a new grab interactable, follow these steps:
1. Add the 'XR Grab Interactable' component. This should also add a 'Rigidbody' if there wasn't one already.
2. Add some sort of collider if there wasn't one already. Try to avoid using mesh colliders and use compound colliders if necessary.
3. In the 'Rigidbody' component set 'Interpolate' to 'Interpolate'
4. In the 'XR Grab Interactable' component, set 'Movement Type' to 'Velocity Tracking.' This prevents held objects from phasing through the environment
5. Set the game object's layer to 'Interactables'

Note: for objects that need to sync over the network, add the 'XR Grab Network Interactable' instead of the normal grab interactable. (For more info look at the network interactables wiki)
