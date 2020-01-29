# MyStore config files general

There are two different types of configuration files, which differ in their use, load access, preparation and structure.

1. [ConVars](https://github.com/shanapu/MyStore/wiki/configs#cfg---console-variables) - SourceMod generated config files **.cfg**
    * `.csgo/cfg/sourcemod/mystore/***.cfg`
2. [KeyValues](https://github.com/shanapu/MyStore/wiki/configs#txt---keyvalues) - tree-based nested *source engine files* **.txt**
    * `.csgo/addons/sourcemod/configs/MyStore/***.txt`


### .cfg - Console Variables

The SourceMod config files are not included in the build package, they are generated after the first start of their plugins. These files includes all Console Variables (ConVar/Cvar). They are mainly used to configure the plugin-specific settings, not item- or feature-specific. The values of ConVars can be changed temporary via the console. Only changes in .cfg files are persist. Detailed information on ConVars can be seen at the [SourceMods Wiki](https://wiki.alliedmods.net/SourceMod_Configuration#Cvars_and_sourcemod.cfg).

The ConVars of the config files will be (re-)loaded everytime after mapstart. Live changes via the console take effect immediately.

All MyStore ConVars named this shema: `mystore_***_***` eg. `mystore_access_flag`.

See plugins wiki site for lists of all ConVars of the plugins
* [core.cfg](https://github.com/shanapu/MyStore/wiki/core) - all settings from the core
* [~~dosh.cfg~~](https://github.com/shanapu/MyStore/wiki/) - settings from dosh module
* [~~drop.cfg~~](https://github.com/shanapu/MyStore/wiki/) - settings from drop module
* [~~gamble.cfg~~](https://github.com/shanapu/MyStore/wiki/) - settings from **all gambling modules** 
* [~~items.cfg~~](https://github.com/shanapu/MyStore/wiki/) - settings from **all item modules** 
* [~~vouchers.cfg~~](https://github.com/shanapu/MyStore/wiki/) - settings from vouchers module
* [~~settings.cfg~~](https://github.com/shanapu/MyStore/wiki/) - all other settings from misc modules (hud,toplist,sell,...)

If MyStore adds new ConVars during development, they will be added at the end of their configuration file during plugin start.


### .txt - KeyValues

The KeyValue config files from the building package, are to be seen as examples and preview. They should show you all configuration, mix and scructuring possibilities. Server operators should modify them before using on productive/public server. KeyValue config files are mainly used in MyStore to configure the item and feature-specific settings. Detailed information on KeyValues can be seen at the [Valve Developer Wiki](https://developer.valvesoftware.com/wiki/KeyValues).

The KeyValues of the config files will be (re-)loaded everytime after mapstart. You can reload it manually via console/chat command or via the admin menu. Live changes are not possible.

See the wiki page of the configuration files for detailed information about the configuration options, keys and their values.
* [~~items.cfg~~](https://github.com/shanapu/MyStore/wiki/core) - configure, groupe and pack the specific items of the store together
* [earnings.cfg](https://github.com/shanapu/MyStore/wiki/earnings_config) - configure how a player get credits based on status and event
* [discount.cfg](https://github.com/shanapu/MyStore/wiki/discount_config)- configure and schedule the different discounts of the store
* [~~defaultitems.cfg~~](https://github.com/shanapu/MyStore/wiki/) - configure default items a player owns on join/start

If MyStore adds new KeyValues during development, you have to add them manualy to your config files.