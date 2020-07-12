The plugin works out-of-the-box. But you can change its configuration by editing the `config.yml` file in the data folder. This page summarizes all options and what you can do with these.

> ℹ️ You can follow the link to go to the original config file **(it contains the default values)**:
> [config.yml](https://github.com/utarwyn/EnderContainers/blob/master/plugin/src/main/resources/config.yml)

### General configuration

| Key | Description |
| --- | ----------- |
| debug | activate debug logs used to find bugs or performance issues |
| locale | determine which default locale have to be used |
| disabledWorlds | list of worlds in which the plugin will be disabled |

### Enderchests configuration
All these options are in the `enderchests` section.

| Key | Description |
| --- | ----------- |
| max | max amount of enderchests your players may unlock |
| default | amount of enderchests your players will have by default |
| onlyShowAccessible | hide the blocked enderchests in the chests' list |
| useVanillaEnderchest | use the vanilla enderchest as the first enderchest |

### MySQL configuration
> ➡️ Find more info on [this Wiki page](https://github.com/utarwyn/EnderContainers/wiki/Use-with-a-database).

### Miscellaneous configuration
All these options are in the `others` section.

| Key | Description |
| --- | ----------- |
| blockNametag | show a formatted hologram above enderchest blocks |
| updateChecker | automatically check for updates |
| useExperimentalSavingSystem | use an experimental and unstable saving system |
| globalSound | play a global sound when a player opens/closes an enderchest |
