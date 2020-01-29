# FAQ - Frequently Asked Questions

**This is a compilation of information on particularly frequently asked questions and frequently occurring problems**

---
<details>
  <summary>When will you fix bug XYZ? / When do you think MyStore is going stable?</summary>

---

> I can't answer these questions. Even if I could, I wouldn't do it.
> I do this in my spare time. Nobody pays me. I don't even run my own cs:go server!?!
> I code for fun and the belief to help the community by creating something useful. Even if I never finish this project, people might have gotten inspiration, ideas and motivation. This and the fun of programming is worth it all.
> 
> Don't hurry me! Don't annoy me!

</details>

---
<details>
  <summary>Where can I find more skins/models?</summary>

---

> * https://gamebanana.com/games/4660  
> * http://gamer-lab.com/eng/mdl_source  
> * https://www.gg-elite.net/thread/1766-s-low-net-techknow-skins-f%C3%BCr-cs-s/?s=3716777b4b46e1b08835025329ab86ef91110e0a  
> * https://www.gg-elite.net/wsif/category/322-skins/  
> * https://gun-game.ucoz.com/load/server_side_models/79
> * https://en.ds-servers.com/skins/csgo/server-side-players/
> * http://andi67.bplaced.net/Forum/viewforum.php?f=38
> * http://csgomodels.eu/models?page_size=1000

list of sources from shipped resources: https://github.com/shanapu/MyStore/blob/master/resources.txt

</details>

---
<details>
  <summary>The config files are not getting generated</summary>

---


> MyStore only generate the .cfg files in `./cfg/sourcemod/MyStore/` **not in** `./addons/sourcemod/configs/MyStore/`
> 
>   * You must do a full server restart. Only map changing isn't enough.

</details>

---
<details>
  <summary>Can I add/bind perks like speed & health to a player skin/model?</summary>

---

> Yes, and even more perks, weapons, accessories and commands! This feature is called attributes and explained in [attributes wiki page](https://github.com/shanapu/MyStore/wiki/Attachment)

</details>

---
<details>
  <summary>Can I use MyStore with SQLite?</summary>

---

> Yes, but you can't use all features (e.g. vouchers) for now. I'm working on it. **But, I generally recommend the use of MySQL.**

</details>

---
<details>
  <summary>Can I use same database from original Zephyrus Store?</summary>

---

> For now, no.
> When MyStore is ready for a stable release on AM, there will be either a sql script, a sourcemod plugin or a php script to 'translate the database' from zephyrus to mystore.

</details>

---
<details>
  <summary>Can I use plugins/modules from original Zephyrus store?</summary>

---

> Nope, unfortunately not. MyStore has own & new natives and some structure changes to the original.

</details>

---
<details>
  <summary>Can I/you edit plugins/modules from original Zephyrus store to work with MyStore?</summary>

---

> Yes! It should be very easy for every plugin developer to port their plugins to MyStore with help of the well commented [MyStore include file](https://github.com/shanapu/MyStore/blob/master/scripting/include/mystore.inc)
> 
>   * If you cannot do it yourself or the original plugin author is not available, you can open a [Feature Request](https://github.com/shanapu/MyStore/issues/new/choose)

</details>

---
<details>
  <summary>Player get kicked with reason: Disconnect: Pure server: file [GAME]\materials/XXXXX does not match the server's file</summary>

---

> You haven't configured your server to use custom game resources.
> 
>   * First read this: https://developer.valvesoftware.com/wiki/Pure_Servers  
>   * Edit your `pure_server_whitelist.txt` like [~~this example~~](https://gist.github.com/shanapu/c342c6e2e3ad105a15a203609d65165d#file-pure_server_whitelist-txt-L33-L47)
>      * **Not recommended:** Instead of edit `pure_server_whitelist.txt` set `sv_pure 0` in your `server.cfg`

</details>

---
<details>
  <summary>There are Big red error boxes instead of models</summary>

---

> You have a problem with your FastDL files.
> 
>   * Check that you have all the necessary files on your game server & FastDL server. [Installation Guide](https://github.com/shanapu/MyJailbreak/wiki/Installation)
>   * When connecting to the server, check that all necessary files have been downloaded. After connecting, open the client console and search for something like this:
> ```
> Downloading http://YourFastDL.tld/csgo/models/player/custom_player/legacy/security/security.mdl.bz2 
> Download finished!
> ```
>   * If the download failed. Try your FastDL URL in a browser. Files should be downloadable.  
>   * If file not downloadable, google for "FastDL problems" or ask in your favorit sourcemod forum.  

</details>

---
<details>
  <summary>Black icons above players head instead of emotes</summary>

---

> You have a problem with your FastDL files.
> 
>   * Check that you have all the necessary files on your game server & FastDL server. [Installation Guide](https://github.com/shanapu/MyJailbreak/wiki/Installation)
>   * When connecting to the server, check that all necessary files have been downloaded. After connecting, open the client console and search for something like this:
> ```
> Downloading http://YourFastDL.tld/csgo/models/player/custom_player/legacy/security/security.mdl.bz2 
> Download finished!
> ```
>   * If the download failed. Try your FastDL URL in a browser. Files should be downloadable.  
>   * If file not downloadable, google for "FastDL problems" or ask in your favorit sourcemod forum.  

</details>

---
I have this error:
<details>
  <summary>KeyValues Error: LoadFromBuffer: missing { in file addons\sourcemod\configs\MyStore\items.txt</summary>

---

> I would say the error is really self explaining. You have a missing `{` in your item.txt

</details>

---
I have this error:
<details>
  <summary>KeyValues Error: RecursiveLoadFromBuffer:  got } in key in file addons\sourcemod\configs\MyStore\items.txt</summary>

---

> Almost the same error as the one above. There is a missing `}` in your item.txt

</details>

---
I have this error:
<details>
  <summary>[SM] Exception reported: Failed to read configs/MyStore/items.txt</summary>

---

> There is an error in your item.txt. Normaly this error is coming together with on of the above errors. > Check your your item.txt for a missing `}`,`{` or `"` 

</details>

---
I have this error:
<details>
  <summary>[SM] Fatal error encountered parsing translation file "MyStore.phrases.txt" [SM] Error (line 0, column 0): Stream failed to open</summary>

---

> The translation file `MyStore.phrases.txt` in `./addons/sourcemod/translation/` is missing or corrupt.
>   * Check your installation to see if this file exists in its location.
>   * If corrupt, [download file from github](https://raw.githubusercontent.com/shanapu/MyStore/master/translations/mystore.phrases.txt) and reupload to your server.
>   * Still corrupt? [Report an Bug](https://github.com/shanapu/MyStore/issues/new/choose)

</details>

---

I have this error:
<details>
  <summary>[SM] Failed to load plugin "mystore_XXXXX.smx": Unable to load plugin (no debug string table)</summary>

---

> You are using binaries (.smx) compiled for a newer version of sourcemod than you installed on your server.  
>   * Check your sourcemod installtion version by type `sm version` in server console.
> 
> **Either** install right MyStore version
>   * Download [MyStore build package](https://shanapu.de/MyStore/) matching your sourcemod server version. (Compiled with Sourcemod 1.XX) 
>   
> **or** update sourcemod
> 
>   * Check alliedmodders wiki for full [sourcemod upgrading guide](https://wiki.alliedmods.net/Upgrading_SourceMod)

</details>

---

I have this error:
<details>
  <summary>[SM] Exception reported: Language phrase "xxxxx_xxxxxx" not found</summary>

---

> There is a missing phrase in `MyStore.phrases.txt`. Most likely outdated.
>   * Open `./addons/sourcemod/translation/MyStore.phrases.txt` in an editor and search for the missing phrase
>   * If the phrase is still missing, [download file from github](https://raw.githubusercontent.com/shanapu/MyStore/master/translations/mystore.phrases.txt) and reupload to your server.
>   * Still corrupt? [Report an Bug](https://github.com/shanapu/MyStore/issues/new/choose)

</details>

---

<details>
  <summary>My question is not listed</summary>

---
> If your problem / question is not listed here:
>   * Read all [open issues](https://github.com/shanapu/MyJailbreak/issues)
>   * Open an [Feature Request / Report Bug](https://github.com/shanapu/MyStore/issues/new/choose)
</details>