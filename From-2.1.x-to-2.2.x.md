**2.2.x** is a minor technical update. It brings a lot of improvements to the plugin and some features. But this version does not break your installation and the migration should not be too rough for you. **If you have a problem during the migration, contact @utarwyn or open an issue!**

This version supports **Bukkit/Spigot/Paper 1.8 to 1.18**.\
⚠️ I strongly advise you to backup your players' data before using this new version! An error or bug can happen at every time!

## Language file

Two keys has been **added** to manage wordings for the pagination system:
* **menus.previous_page**: `&c≪ Previous page`
* **menus.next_page**: `&cNext page ≫`

Two keys has been **added** to manage errors when using commands:
* **errors.cmd_invalid_parameter**: `Parameter &6%param% &cis not valid.`
* **errors.cmd_wrong_argument_count**: `Wrong argument count. &6/ecp help &cto show the plugin's help!`

The key **commands.unknown** is no longer used.

> ℹ️ Need more details? See the new default language file here: *soon*.

## Configuration file

* Configuration key **enabled** has been removed.
* Both configuration keys **enderchests.max** and **enderchests.default** now got no maximum.
* The plugin can be connected to a secured **MySQL** server over **SSL**! *(highly recommended)* See how to configure it [here](https://github.com/utarwyn/EnderContainers/wiki/Use-with-a-database#2-secure-the-connection-with-ssl).

> ℹ️ Need more details? See the new default configuration file here: *soon*.

## Other things

* The size of the final Jar file has been slightly reduced.
* Integration with **Citizens** has been removed. Need it? Open an issue!
* Support of PlotSquared 3-4 has been removed too.
* A lot of improvements has been done to the integrations! See how to use them [here](https://github.com/utarwyn/EnderContainers/wiki/Integrations).