Save players by setting the relevant attributes in [`CfgGradPersistence`](configuration#players) to `1`.

When [saving the mission](usage), all players will be saved. Additionally every player that disconnects will be saved before his unit is deleted.

All players will be loaded on mission start. JIP players will be loaded automatically.

## Attributes

Attribute           | Default Value | Explanation
--------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------
savePlayerInventory | 1             | 0/1 - Toggles saving of player inventories.
savePlayerDamage    | 1             | 0/1 - Toggles saving of player health.
savePlayerPosition  | 1             | 0/1 - Toggles saving of player position.
savePlayerMoney     | 1             | 0/1 - Toggles saving of player money. Needs [GRAD ListBuymenu](https://github.com/gruppe-adler/grad-listBuymenu) or [GRAD Moneymenu](https://github.com/gruppe-adler/grad-moneyMenu)
