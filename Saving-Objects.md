Save objects by setting the relevant attributes in [`CfgGradPersistence`](configuration#objects) to `>1`.

When saving editor-placed objects, keep in mind that all saved objects will be created on mission load. This means there will be duplicates, unless you delete all objects that have a save state from the editor.

## Values

Value | Explanation
------|------------------------------------------------------------------------------------------------
0     | disabled
1     | editor-placed objects only
2     | all objects
3     | only objects that were created during the mission (either user placed or by script/module/Zeus)

## Attributes

Attribute      | Default Value | Explanation
---------------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------
saveUnits      | 1             | 0/1/2/3 - AI units.
saveVehicles   | 1             | 0/1/2/3 - Vehicles, static weapons, certain objects.
saveContainers | 1             | 0/1/2/3 - Containers such as ammo boxes.
saveStatics    | 1             | 0/1/2/3 - Static objects such as houses, walls, trees, etc.
