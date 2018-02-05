This page explains you how to configure the plugin easily.\
You have also all details for each configuration key.

>
> **An example of the config file can be found here:**
> [config.yml](https://github.com/utarwyn/EnderContainers/blob/master/src/main/resources/config.yml)
>

### Global configuration

| Configuration key | Description | Default value |
| ----------------  | ----------- | ------------- |
| `enabled` | If you want to enable or disable the plugin | true |
| `debug` | **ADVANCED** Only when you want to have more details for debugging | false |
| `locale` | Used to determine which locale file the plugin will use in the *locales/* folder | `en` |
| `disabledWorlds` | A list of worlds in which the plugin will be disabled | `example` |

### Chests configuration

| Configuration key | Description | Default value |
| ----------------  | ----------- | ------------- |
| `enderchests.max` | Maximum of enderchests players could unlock | `27` |
| `enderchests.default` | Number of chests that players have by default without permission | `1` |
| `enderchests.onlyShowAccessible` | Hide or not all inaccessible enderchests in the chests' list menu | false |
| `enderchests.useVanillaEnderchest` | Use the vanilla enderchest for the first slot in the list menu. | true |

### MySQL configuration

> You have to change this section only if you want to use MySQL to store data.

| Configuration key | Description | Default value |
| ----------------  | ----------- | ------------- |
| `mysql.enabled` | Enable MySQL for storing data | false |
| `mysql.host` | Host of your MySQL server | `localhost` |
| `mysql.port` | Port of your MySQL server | `3306` |
| `mysql.user` | Username for accessing database | `root` |
| `mysql.password` | Password for accessing database | *empty* |
| `mysql.database` | Name of the database where plugin data will be stored | `example` |
| `mysql.tablePrefix` | Prefix used before plugin tables to differentiate them | `ec_` |

### Miscellaneous configuration

> You can change what you want in this category, all options are optionals.

| Configuration key | Description | Default value |
| ----------------  | ----------- | ------------- |
| `others.blockNametag` | Appears a formatted title above enderchests | false |
| `others.updateChecker` | Check for updates? | true |
| `others.useExperimentalSavingSystem` | Use an optimized saving system (don't save all items data) | false |
| `others.globalSound` | Use a global sound when a player opens/closes an enderchest | true |
