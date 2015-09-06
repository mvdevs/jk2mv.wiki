_This pages goal is only to explain what's different in JK2MV and is not intended to be a full documentation of how to host a server._

Hosting a server is - at least nearly - the same it was with original JK2 versions.
To host a server with JK2MV you can either use the client or the dedicated server executable.
However, it is recommended to use the dedicated version as it is more optimized for this purpose.

# Advantages
Even if you don't want / can't use the JK2MV clientside, hosting your server with JK2MV has several advantages with nearly zero disadvantages.
* Fixes all known security holes and a lot of other bugs.
* No library workarounds / additional library installation needed on linux.
* Native 64 bit support.
* Compatible with legacy clients.
* Compatible with most modifications.
* You can use a dedicated server on MacOSX. There never has been a dedicated server for MacOSX before.
* More secure executable due to support for DEP / ASLR.
* Easy to compile by yourself.

# HTTP Downloads
JK2MV extends JK2's download system by HTTP-Downloads. These are way faster than the regular and now considered legacy (but still fully supported) UDP-Downloads. However, it works over HTTP so you need a server to actually provide this functionality. JK2MV makes this step very easy for you. It has an HTTP-Server integrated. It works exactly the same way sv_allowdownload did except that it is way faster. Have a look at mv_httpdownloads and mv_httpserverport for more information. _Clients on your server also need JK2MV for this to actually work, of course._

## Reflists
You can block and/or force referencing (referenced file = file a client is asked to download) specific pk3 files. By default, JK2 decides whether a file should be referenced or not by it's usage. For example, a map ffa_bigmap.pk3 is only referenced if it's currently running. However, you may have pk3 files you never want to be downloaded, or e.g. files which contain new saber sounds which - by default - aren't referenced by the server but you still want your clients to download them. This is where JK2MV's reflists are very helpful.

**ref_whitelist.txt**  
If this file is found in base or in your current fs_game directory only files listed in it are ever going to be referenced.

**ref_blacklist.txt**  
If this file is found in base or in your current fs_game directory all files except for the ones listed in it can be referenced.

**ref_forcelist.txt**  
If this file is found in base or in your current fs_game directory pk3 files listed in it are always referenced, no matter whether they are in use or not. Please note that clients are never forced to download the file. They can always deny to download it.

An example list:
```
base/ffa_bigmap.pk3
base/ffa_tmbj.pk3
DS-Online/clientside.pk3
```

You can use all of these files together. However, you should avoid using ref_whitelist and ref_blacklist together.
You can view the currently referenced files of your server with the sv_referencedPakNames cvar.

# Cvars
The following is an explanation of cvars newly introduced in JK2MV. 

**mv_serverversion**  
Valid values: "auto", "1.04", "1.03", "1.02"  
Default value: "1.04"  
Decides which gameversion the server will run on.
"auto" will host a 1.04 server if assets5.pk3 is found, 1.03 if assets2.pk3 is available and if only assets0.pk3 and assets1.pk3 can be found it will host a 1.02 server.
_Make sure you have only mods compatible with the hosted gameversion in your base/mod directory. The dedicated server expects you to know what you are doing._

**mv_httpdownloads**  
Valid values: "1", "0"  
Default value: "0"  
Switches http downloads on and off.

**mv_httpserverport**  
Valid values: 0-65535 (TCP Port), Any URL (http://...)  
Default value: "0"  
If a number is provided it decides on which TCP port the builtin HTTP-Server will listen on. If set to zero it will automatically choose a port between 18200 and 18215, trying every single one till it finds an unused port. Make sure that this port is opened in your Firewall / NAT.  
Since JK2MV 1.1 external HTTP Servers are supported. The URL should point to the GameData directory of your file server. Note that clients also need at least JK2MV 1.1 in case you are using a URL. Older JK2MV versions will not detect the availability of HTTP Downloads in this case. 

**mv_fixnamecrash**  
Valid values: "1", "0"  
Default value: "1"  
Blocks the use of chars from the extended ASCII table which can cause a crash if used correctly.

**mv_fixforcecrash**  
Valid values: "1", "0"  
Default value: "1"  
Blocks the use of malformed forceconfig strings which can cause a crash if used correctly.

**mv_fixgalaking**  
Valid values: "1", "0"  
Default value: "1"  
Blocks the use of "galak_mech" as a playermodel on the serverside so legacy clients will not crash. Only useful in 1.02 mode.

**mv_fixbrokenmodels**  
Valid values: "1", "0"  
Default value: "1"  
Blocks the use of "kyle/fpls" and "morgan" as a playermodel. These models have invisible parts and thus are some kind of ghosting. Only useful in 1.02 mode.

**mv_fixturretcrash**  
Valid values: "1", "0"  
Default value: "1"  
Removes all blaster missiles from the game before hitting the engine limit to prevent players from crashing a server with the turret/sentry.

**mv_blockchargejump**  
Valid values: "1", "0"  
Default value: "1"  
Blocks a hack which can be used to jump higher then normally possible.

**mv_blockspeedhack**  
Valid values: "1", "0"  
Default value: "1"  
Blocks the speedhack which can be used to run faster.

_As an experienced player you may have noticed that the list for cvars for security bugs is not complete. (q3dirtrav for example). This is due to the lack of need for them. All of these bugs listed above could be fixed in a better way inside the game module. So you could turn off JK2MV's fix and use the fix of the mod you are using._