Objects that should be able to hook to a part of the environment for player utility should follow these steps
(e.g. a deep fryer basket that hooks to the edge of the oil pool, a lid that hooks to a sauce container)
1. Add the 'Hookable' Component to the object that you want to hook
2. Create a Transform for the position you want the object to hook to. Both position and rotation matter for this. The easy way to do this is to create an empty child for the object when its in the position you want then un-nest it (it will retain all of the appropriate transform values)
3. Create an empty child that is on the same nesting level as your hookable object (this will serve as a hooks folder just in case you want to use multiple hooks)
4. Nest the Transform from step 2 into the hooks folder
5. Link the hooks folder to the appropriate field in the component