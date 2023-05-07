## Supported plugins (sorted alphabetically):

* [ChestSort (v9.5+)](#chestsort)
* [EssentialsX](#essentialsx)
* [Factions (v1, v2, FactionsUUID)](#factions)
* [PlotSquared (v5)](#plotsquared)
* [WorldGuard (v6, v7)](#worldguard)

:arrow_right: If you want that **EnderContainers** supports other plugins/tools, let us know in the issue section!


***


### ChestSort

Supported versions: **9.5+**\
Download the plugin: [Follow this link](https://www.spigotmc.org/resources/chestsort-api.59773/)\
Author: *mfnalex*

This integration enables item sorting in all your enderchests like regular chests.\
Check ChestSort configuration to modify that behavior. [More info here](https://github.com/JEFF-Media-GbR/Spigot-ChestSort/blob/a54e4e3f4274b898d88134d053691b44e674f77e/src/main/resources/config.yml#L237)


***


### EssentialsX

Supported versions: **2+**\
Download the plugin: [Follow this link](https://www.spigotmc.org/resources/essentialsx.9089/)\
Authors: *drtshock, md678685, vemacs, SupaHam*

This integration disables the `/enderchest` command from the **EssentialsX**
plugin to force the usage of the one in **EnderContainers**. You can disable
this behavior by adding the command in **EssentialsX** through the config
`overridden-commands`.


***


### Factions

Supported versions: **1+, 2+ and [FactionsUUID](https://www.spigotmc.org/resources/factionsuuid.1035/)**

This integration protects enderchests from being used by unexpected players in a Faction zone.\
Basically it prevents enemies of a faction to open enderchests in all of its zones.


***


### PlotSquared

Supported versions: **ONLY 5+**\
Download the plugin: [Follow this link](https://www.spigotmc.org/resources/plotsquared-v5.77506/)\
Authors: *I-S, Citymonstret, Empire92, MattBdev, dordsor21, NotMyFault, SirYwell*

This integration protects enderchests from being used by unexpected visitors in plots.
So you can't use chest, if:

* you are not an operator **AND**
* you are not added on the plot **AND**
* the plot has the flag USE with the block type ENDER_CHEST.


***


### WorldGuard

Supported versions: **6+ AND 7+**\
Download the plugin: [Follow this link](https://www.enginehub.org/worldguard/)\
Authors: *EngineHub.org*

This integration protects enderchests from being used in protected zones.
So you can't use chest, if:

* you are not an operator **AND**
* you can't interact on the zone: flag **chest-access** is denied (or a parent like **interact** and **use**).
