## Loading
With `loadOnMissionStart` the mission is loaded automatically. 

To load the mission manually (excluding players) you can use [[grad_persistence_fnc_loadMission|loadMission]] or the admin chat-command `#gradpersistenceLoad`. This only works for logged admins, not for voted admins. 

To load all players you can use [[grad_persistence_fnc_loadAllPlayers|loadAllPlayers]] or the admin chat-command `#gradpersistenceLoadPlayers`. This only works for logged admins, not for voted admins.

## Saving
JIP and disconnecting players are saved automatically. Saving the mission needs to be done manually. Either with [[grad_persistence_fnc_saveMission|saveMission]] or with the admin chat-command `#gradpersistenceSave`. This only works for logged admins, not for voted admins.

## Exclusions
You can exclude objects/groups from saving by setting the variable `grad_persistence_isExcluded` to true.

### Example:

```sqf
if (isServer) then {
    _group setVariable ['grad_persistence_isExcluded',true];
    _unit setVariable ['grad_persistence_isExcluded',true];
    _object setVariable ['grad_persistence_isExcluded',true];
    _playerUnit setVariable ['grad_persistence_isExcluded',true];
};
```

## Next Page
That's all you need to know. There are a number of functions that can further help you with mission implementation.

[![](http://i.imgur.com/G0ZmvsF.png)](Functions)
