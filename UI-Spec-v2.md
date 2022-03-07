1. Objects with a 'Description' component should show the name specified there instead of the object's tag for the object name in the UI. Also, the description there should be shown at the bottom of the UI window under the normal stats. If this component is not in an interactable object, go ahead and just use the tag as normal.
2. The Cookable component also includes a callable sear status now. If isSearable is true in Cookable, this sear status should be shown in the UI.
3. Plate UI should show when something is missing from the plate in the UI. The easiest way to do this would probably be to write a script that accepts a transform (for most plates this would be the transform named 'hitbox') and checking if any of the tags in the children of that transform are not 'occupied.' When an object gets added to a plate, it goes to the transform that shares the same tag as it then sets the tag for that transform as 'occupied.'
4. Plate UI should show when sauce or soup is missing by checking if the plate has a 'LiquidContainer' component and if the currentVolume is 0.
5. Individual fooditems should show when required seasonings are missing (their values are 0 in the seasoning component). 
- Steak: salt, pepper
- Fries: salt, parsley
- Chicken (breast and wings): salt, pepper, parsley
- Vegetables: salt, pepper
- French onion soup: parsley
6. The onion soup dish should indicate that the cheese still needs to be torched if the toastingTime field < 10.
7. Truncate any float values shown to 1 decimal point
8. Temperature should be shown in Fahrenheit and not Celsius (there's already a method in Temperature that will do the confusion
9. Add recipe steps (will write another wiki page with this info) to the UI along with a small picture of the dish (use the dish prefabs). The user should now press 'A' to hide the UI, and 'X' and 'Y' as up/down to cycle between recipe pages and the stat page. On other words, there should be 6 pages for the UI (stat page (default), Table Bread, Steak Frites, French Onion Soup, Crab Cakes, Roast Chicken)

