### Unlock a chest for a player

The permission to make a vault accessible to a player is **`endercontainers.open.[number]`**.\
You can also define the amount of unlocked chests by default through the configuration key `enderchests.default` 
 of the plugin (default is 1).

:warning: Chests numbering starts at 0 in the permission system.\
:arrow_right: So, to make the chest #3 available, add the permission **endercontainers.open.2** to the player. It will result in this:

![Chest #3 unlocked](https://i.imgur.com/jzrXeia.png)

***

### Unlock a line in all chests of a player

You can modify chests size by adding/removing lines to them. Default is 3 lines. **BUT** you need to meet these requirements :
* You can only choose an amount from 1 to 6
* If the first chest is managed by Bukkit (config key `enderchests.useVanillaEnderchest`), you can't edit its size

The permission to change the size of all chests of a player is **`endercontainers.slots.row[number]`**.

:arrow_right: To put 5 rows in all chests of a player, add the permission **endercontainers.slots.row5** to it. It will result in this:

![Unlock 5 rows in all chests](https://i.imgur.com/VfHmobA.png)

***

### Unlock a row in one player chest

The permission to change the size of one chest of a player is **`endercontainers.slots[slot].row[number]`**.\
This permission have same requirements and can be overwritten by the above one which is more generic.

:warning: Chests numbering starts at 0 in the permission system.\
:arrow_right: To put 4 rows in the chest #8 of a player, add the permission **endercontainers.slot7.row4** to it. It will result in this:

![Unlock 4 rows in the chest #8](https://i.imgur.com/XWrGquK.png)