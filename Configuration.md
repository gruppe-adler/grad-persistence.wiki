You can configure this module in your `description.ext`. This is entirely optional however, since every setting has a default value.  
Add the class `CfgGradPersistence` to your `description.ext`, then add any of these attributes to configure the module.

## Attributes

Attribute            | Default Value | Explanation
---------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
missionTag           | missionName   | The tag that everything in this mission will be saved under. Two missions with the same tag will overwrite each other when saving, even on different terrains. One mission can load the data of a different mission, if they are both saved under the same tag.
loadOnMissionStart   | 1             | Toggles automatic loading on start of mission.
missionWaitCondition | "true"        | Condition before data will be automatically loaded. Also applies to automatic loading of JIP players.
playerWaitCondition  | "true"        | Condition before a player will be loaded. Passed parameters are `[unit,side of unit,unit classname,unit roleDescription]`
saveUnits            | 1             | Toggles saving of AI units. 0 to disable, 1 to save only units that were not placed in the editor, 2 to save all units, 3 to save only editor placed units
saveVehicles         | 1             | Toggles saving of vehicles, static weapons, certain objects. 0,1,2,3 same as `saveUnits`
saveContainers       | 1             | Toggles saving of containers such as ammo boxes. 0,1,2,3 same as `saveUnits`
saveStatics          | 1             | Toggles saving of static objects such as houses, walls, trees, etc. 0,1,2,3 same as `saveUnits`
saveMarkers          | 0             | Toggles saving of markers. 0,1,2,3 same as `saveUnits`. Of user created markers, only those in global channel will be saved. [...read more](Saving-Markers)
saveTasks            | 0             | Toggles saving of tasks. 0 to disable, 1 to enable. Only saves tasks that are assigned globally or to a side. [...read more](Saving-Tasks)
saveTriggers         | 0             | Toggles saving of triggers. 0 to disable, 1 to enable, 2 to enable and re-execute the statements of triggers which have already been activated. [...read more](Saving-Triggers)
savePlayerInventory  | 1             | Toggles saving of player inventories. 0 to disable, 1 to enable.
savePlayerDamage     | 1             | Toggles saving of player health. 0 to disable, 1 to enable.
savePlayerPosition   | 1             | Toggles saving of player position. 0 to disable, 1 to enable.
savePlayerMoney      | 1             | Toggles saving of player money. Needs [GRAD ListBuymenu](https://github.com/gruppe-adler/grad-listBuymenu) or [GRAD Moneymenu](https://github.com/gruppe-adler/grad-moneyMenu)
saveTeamAccounts     | 1             | Toggles saving of shared team money. Needs [GRAD ListBuymenu](https://github.com/gruppe-adler/grad-listBuymenu)

## Custom Variables
You can save custom variables by adding the `customVariables` class to `CfgGradPersistence` and then adding a class per variable with the following attributes:

Attribute    | Explanation
-------------|----------------------------------------------------------------------
varName      | String - The variable's name.
varNamespace | String - The variable's namespace.
public       | 0/1 - Make variable public. (third setVariable parameter)

[...read more](Saving-Variables)

## Example

```sqf
class CfgGradPersistence {
    missionTag = "my_persistent_mission";
    loadOnMissionStart = 1;
    missionWaitCondition = "true";
    playerWaitCondition = "true";

    saveUnits = 2;
    saveVehicles = 1;
    saveContainers = 1;
    saveStatics = 1;
    saveMarkers = 0;
    saveTasks = 0;
    saveTriggers = 0;

    savePlayerInventory = 1;
    savePlayerDamage = 0;
    savePlayerPosition = 0;
    savePlayerMoney = 1;

    saveTeamAccounts = 0;

    class customVariables {
        class var1 {
            varName = "mcd_myVariable_test";
            varNamespace = "mission";
            public = 0;
        };
        class var2 {
            varName = "mcd_myPublicVariableOnAUnit_test";
            varNamespace = "unit";
            public = 1;
        };
    };
};
```

## Next Page
Alright, configuration complete. Let's take a look at how to actually use it.

[![](http://i.imgur.com/G0ZmvsF.png)](Usage)
