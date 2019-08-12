# Installation guide

Installing MyStore should be as easy as installing any other sourcemod plugin with MySQL support.
~~MyStore is preconfigured and shipped with latest version of [Drixevels Chat-Processor](https://github.com/Drixevel/Chat-Processor), item models, materials & sounds. It can be added with almost no configuration changes for testing.~~

## Prerequisites
Basic knowledge in Sourcemod and in handling a cs:go server, using a web browser, unpacking archives, uploading files and using a MySQL database are basic requirements.

* cs:go server with sourcemod 1.9+
* mysql database server (no SQLite)
* FastDL webserver for resources

## Uploading/Installing

1. Download the [**latest release**](https://shanapu.de/MyJailbreak/) and unzip somewhere
2. Open **gameserver** folder and upload the folders ```addons/```, ```cfg/```, ```materials/```, ```models/```, ```particles/``` & ``` sound/``` to **your gameservers** root ```csgo/``` directory  
3. ~~Open **fastDL** folder and upload the folders ```materials/```, ```models/```, ```particles/``` & ```sound/``` in the fastDL/ directory* to **your FastDownload server**~~
4. Open on your server the file ```./addons/sourcemod/configs/database.cfg``` in an editorand add following part:
```
	"mystore"
	{
		"driver"			"mysql"
		"host"				"<IP to your MySQL server>"
		"database"			"<Your Database Name>"
		"user"				"<Your Database User>"
		"pass"				"<Your Database Password>"
	}
```
5. Fill your MySQL server credentials into the <placeholders> and save the file
6. Re/Start your server
7. Have fun! Give feedback!

## Check installation

Some steps you can check your installation for errors.

* In your server console (not client console), type: ```sm plugins list```
    * The output should look like this:
```
[SM] Listing 89 plugins:
  01 "Admin File Reader" (1.9.0.6281) by AlliedModders LLC
  02 "Admin Help" (1.9.0.6281) by AlliedModders LLC
  03 "Admin Menu" (1.9.0.6281) by AlliedModders LLC
  04 "Anti-Flood" (1.9.0.6281) by AlliedModders LLC
  05 "Basic Ban Commands" (1.9.0.6276) by AlliedModders LLC
  06 "Basic Chat" (1.9.0.6281) by AlliedModders LLC
  07 "Basic Comm Control" (1.9.0.6281) by AlliedModders LLC
  08 "Basic Commands" (1.9.0.6281) by AlliedModders LLC
  09 "Basic Info Triggers" (1.9.0.6281) by AlliedModders LLC
  10 "Basic Votes" (1.9.0.6276) by AlliedModders LLC
  11 "Chat-Processor" (2.2.0) by Keith Warren (Drixevel)
  12 "Client Preferences" (1.9.0.6281) by AlliedModders LLC
  13 "Fun Commands" (1.9.0.6276) by AlliedModders LLC
  14 "Fun Votes" (1.9.0.6276) by AlliedModders LLC
  15 "MapChooser" (1.9.0.6281) by AlliedModders LLC
  16 "MyStore - MyResurrection of the Resurrection" (0.1) by shanapu, Zephyrus
  17 "ms\mystore_gamble_coinflip.smx"
  18 "ms\mystore_gamble_crowns.smx"
  19 "ms\mystore_gamble_dice_wip.smx"
  20 "ms\mystore_gamble_jackpot.smx"
  21 "ms\mystore_gamble_roulette.smx"
  22 "ms\mystore_gamble_teambet.smx"
  23 "ms\mystore_item_admin.smx"
  24 "ms\mystore_item_attachment.smx"
  25 "ms\mystore_item_attribute.smx"
  26 "ms\mystore_item_attributes.smx"**
  27 "ms\mystore_item_bulletsparks.smx"
  28 "ms\mystore_item_bullet_tracer.smx"
  29 "ms\mystore_item_command.smx"
  30 "ms\mystore_item_connect.smx"
  31 "ms\mystore_item_cpsupport.smx"
  32 "ms\mystore_item_deathsound.smx"
  33 "ms\mystore_item_dmgtext.smx"
  34 "ms\mystore_item_emote.smx"
  35 "ms\mystore_item_emotes.smx"
  36 "ms\mystore_item_firstpersondeath.smx"
  37 "ms\mystore_item_flashlight.smx"
  38 "ms\mystore_item_godmode.smx"
  39 "ms\mystore_item_gravity.smx"
  40 "ms\mystore_item_grenmodel.smx"
  41 "ms\mystore_item_grentrail.smx"
  42 "ms\mystore_item_health.smx"
  43 "ms\mystore_item_hitsound.smx"
  44 "ms\mystore_item_infinityammo.smx"
  45 "ms\mystore_item_info.smx"
  46 "ms\mystore_item_instabomb.smx"
  47 "ms\mystore_item_jetpack.smx"
  48 "ms\mystore_item_jihad.smx"
  49 "ms\mystore_item_jumps.smx"
  50 "ms\mystore_item_laserpointer.smx"
  51 "ms\mystore_item_lasersight.smx"
  52 "ms\mystore_item_light.smx"
  53 "ms\mystore_item_mvpsound.smx"
  54 "ms\mystore_item_nofalldamage.smx"
  55 "ms\mystore_item_noreload.smx"
  56 "ms\mystore_item_painter.smx"
  57 "ms\mystore_item_parachute.smx"
  58 "ms\mystore_item_particle.smx"
  59 "ms\mystore_item_particles.smx"
  60 "ms\mystore_item_perspective.smx"
  61 "ms\mystore_item_pet.smx"
  62 "ms\mystore_item_playermodel.smx"
  63 "ms\mystore_item_radar.smx"
  64 "ms\mystore_item_respawn.smx"
  65 "ms\mystore_item_sound.smx"
  66 "ms\mystore_item_spawnextra.smx"
  67 "ms\mystore_item_speed.smx"
  68 "ms\mystore_item_spray.smx"
  69 "ms\mystore_item_throwknife.smx"
  70 "ms\mystore_item_trail.smx"
  71 "ms\mystore_item_weapon.smx"
  72 "ms\mystore_item_weaponmodel.smx"
  73 "ms\mystore_misc_defaultitem.smx"
  74 "ms\mystore_misc_discount.smx"
  75 "ms\mystore_misc_dosh.smx"
  76 "ms\mystore_misc_drop.smx"
  77 "ms\mystore_misc_earnings.smx"
  78 "ms\mystore_misc_gift.smx"
  79 "ms\mystore_misc_hud.smx"
  80 "ms\mystore_misc_lootbox.smx"
  81 "ms\mystore_misc_sell.smx"
  82 "ms\mystore_misc_toplists.smx"
  83 "ms\mystore_misc_voucher.smx"
  84 "Nextmap" (1.9.0.6281) by AlliedModders LLC
  85 "Map Nominations" (1.9.0.6281) by AlliedModders LLC
  86 "Player Commands" (1.9.0.6281) by AlliedModders LLC
  87 "Reserved Slots" (1.9.0.6281) by AlliedModders LLC
  88 "Rock The Vote" (1.9.0.6281) by AlliedModders LLC
  89 "Sound Commands" (1.9.0.6281) by AlliedModders LLC
```

## Troubleshooting
If the install failed, and some or all MyStore plugins shows ```<Error>``` check these steps:

* Read the error message below the ```sm plugins list``` output
* Check sourcemod error log file at ```.csgo/addons/sourcemod/logs/errors_XXXXXXX.log```
* Do what the error message tells you, if you don't know what to do:
    1. Search for the error in the [FAQ](https://github.com/shanapu/MyStore/wiki/FAQ)
    2. Google the error with extra tag "sourcemod"
    3. Take a look to the [bugtracker](https://github.com/shanapu/MyStore/issues?q=is%3Aopen+is%3Aissue+label%3Abug) if your issue is already reported: If not: [Report an Bug](https://github.com/shanapu/MyStore/issues/new/choose)

## Updating/Upgrading

1. Backup all your existing config files at ```./addons/sourcemod/configs/MyStore```
    * Backup your database tables - safty first!
2. Download the [**latest release**](https://shanapu.de/MyJailbreak/) and unzip somewhere
3. Open **gameserver/addons/sourcemod** folder, upload and overwrite the folder ```plugins/``` & ```translation/``` to **your** root ```csgo/addons/sourcemod``` directory. Overwrite files if asked.
4. Open **gameserver** folder and upload the folders ``materials/```, ```models/```, ```particles/``` & ``` sound/``` to **your** root ```csgo/``` directory. **DON'T overwrite** files if asked. Just add the new ones.
5. Open **fastDL** folder and upload the folders ```materials/```, ```models/```, ```particles/``` & ```sound/``` in the fastDL/ directory* to **your FastDownload server**. **DON'T overwrite** files if asked. Just add the new ones.
6. Re/Start your server

New ConVars are automatically added to the end of existing config files in ```./cfg/sourcemod/MyStore```

Should there ever be any fundamental changes in the database structure or config files, these will be mentioned in the relase notes and added here.