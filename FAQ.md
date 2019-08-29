# FAQ - Frequently Asked Questions

This is a compilation of information on particularly frequently asked questions and frequently occurring problems

---
### I have this error:  `[SM] Fatal error encountered parsing translation file "MyStore.phrases.txt" [SM] Error (line 0, column 0): Stream failed to open`

The translation file `MyStore.phrases.txt` in `./addons/sourcemod/translation/` is missing or corrupt.
  * Check your installation to see if this file exists in its location.
  * If corrupt, [download file from github](https://raw.githubusercontent.com/shanapu/MyStore/master/translations/mystore.phrases.txt) and reupload to your server.
  * Still corrupt? [Report an Bug](https://github.com/shanapu/MyStore/issues/new/choose)

---
### I have this error:  `[SM] Failed to load plugin "mystore_XXXXX.smx": Unable to load plugin (no debug string table)`

You are using binaries (.smx) compiled for a newer version of sourcemod than you installed on your server.  
  * Check your sourcemod installtion version by type `sm version` in server console.

**Either** install right MyStore version
  * Download [MyStore build package](https://shanapu.de/MyStore/) matching your sourcemod server version. (Compiled with Sourcemod 1.XX) 
  
**or** update sourcemod

  * Check alliedmodders wiki for full [sourcemod upgrading guide](https://wiki.alliedmods.net/Upgrading_SourceMod)

---
### I have this error:  `[SM] Exception reported: Language phrase "xxxxx_xxxxxx" not found`

There is a missing phrase in `MyStore.phrases.txt`. Most likely outdated.
  * Open `./addons/sourcemod/translation/MyStore.phrases.txt` in an editor and search for the missing phrase
  * If the phrase is still missing, [download file from github](https://raw.githubusercontent.com/shanapu/MyStore/master/translations/mystore.phrases.txt) and reupload to your server.
  * Still corrupt? [Report an Bug](https://github.com/shanapu/MyStore/issues/new/choose)

---
### Player get kicked with reason: `Disconnect: Pure server: file [GAME]\materials/XXXXX does not match the server's file`

You haven't configured your server to use custom game resources.

  * First read this: https://developer.valvesoftware.com/wiki/Pure_Servers  
  * Edit your `pure_server_whitelist.txt` like [~~this example~~](https://gist.github.com/shanapu/c342c6e2e3ad105a15a203609d65165d#file-pure_server_whitelist-txt-L33-L47)
    * **Not recommended:** Instead of edit `pure_server_whitelist.txt` set `sv_pure 0` in your `server.cfg`

---
### There are Big red error boxes instead of models

You have a problem with your FastDL files.

  * Check that you have all the necessary files on your game server & FastDL server. [Installation Guide](https://github.com/shanapu/MyJailbreak/wiki/Installation)
  * When connecting to the server, check that all necessary files have been downloaded. After connecting, open the client console and search for something like this:
```
Downloading http://YourFastDL.tld/csgo/models/player/custom_player/legacy/security/security.mdl.bz2 
Download finished!
```
  * If the download failed. Try your FastDL URL in a browser. Files should be downloadable.  
  * If file not downloadable, google for "FastDL problems" or ask in your favorit sourcemod forum.  

---
### Black icons above players head instead of emotes

You have a problem with your FastDL files.

  * Check that you have all the necessary files on your game server & FastDL server. [Installation Guide](https://github.com/shanapu/MyJailbreak/wiki/Installation)
  * When connecting to the server, check that all necessary files have been downloaded. After connecting, open the client console and search for something like this:
```
Downloading http://YourFastDL.tld/csgo/models/player/custom_player/legacy/security/security.mdl.bz2 
Download finished!
```
  * If the download failed. Try your FastDL URL in a browser. Files should be downloadable.  
  * If file not downloadable, google for "FastDL problems" or ask in your favorit sourcemod forum.  

---
### The config files are not getting generated

MyStore only generate the .cfg files in `./cfg/sourcemod/MyStore/` **not in** `./addons/sourcemod/configs/MyStore/`

  * You must do a full server restart. Only map changing isn't enough.

---
### Can I use MyStore with SQLite?

Yes, but you can't use all features (e.g. vouchers) for now. I'm working on it. **But, I generally recommend the use of MySQL.**

---
### Can I use plugins/modules from original Zephyrus store?

Nope, unfortunately not. MyStore has own & new natives and some structure changes to the original.

---
### Can I/you edit plugins/modules from original Zephyrus store to work with MyStore?

Yes! It should be very easy for every plugin developer to port their plugins to MyStore with help of the well commented [MyStore include file](https://github.com/shanapu/MyStore/blob/master/scripting/include/mystore.inc)

  * If you cannot do it yourself or the original plugin author is not available, you can open a [Feature Request](https://github.com/shanapu/MyStore/issues/new/choose)

---
### My question is not listed
If your problem / question is not listed here:
  * Read all [open issues](https://github.com/shanapu/MyJailbreak/issues)
  * Open an [Feature Request / Report Bug](https://github.com/shanapu/MyStore/issues/new/choose)