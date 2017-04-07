## grad_persistence_fnc_clearMissionData
Deletes all saved data of a specific missionTag.

### Syntax  
`[missionTag] call grad_persistence_fnc_clearMissionData`

| Parameter | Explanation                           |
|-----------|---------------------------------------|
| missionTag (optional)    | String - The mission tag of the mission data that is to be deleted. Defaults to current mission's missionTag.   |

### Example
```sqf
["my_persistent_mission"] call grad_persistence_fnc_clearMissionData;
```
