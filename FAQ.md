
[![EmbyKodi_Banner](https://i.imgur.com/hx4cx41.png)](https://emby.media/community/index.php?/forum/99-kodi/)

[![Wiki](https://img.shields.io/badge/get%20started-wiki-brightgreen.svg)](https://github.com/MediaBrowser/plugin.video.emby/wiki) 
[![Forums](https://img.shields.io/badge/report%20issues-forums-3960C1.svg)](https://emby.media/community/index.php?/forum/99-kodi/)
[![Donate](https://img.shields.io/badge/donate-kofi-blue.svg)](https://ko-fi.com/A5354BI)
[![Emby](https://img.shields.io/badge/server-emby-52b54b.svg)](https://emby.media/)
___
## Frequently Asked Questions

*  [I can't see the latest update for Emby for Kodi?](FAQ#i-cant-see-the-latest-update-for-emby-for-kodi)
*  [When Kodi starts, I do not see the **latest content** updates?](FAQ#when-kodi-starts-i-do-not-see-the-latest-content-updates)
*  [My pictures do not display correctly?](FAQ#my-pictures-do-not-display-correctly)
*  [I upgraded from **Krypton to Leia** and now playback doesn't work?](FAQ#i-upgraded-from-krypton-to-leia-and-now-playback-doesnt-work)
*  [Enable the web server to cache artwork. What does it mean?](FAQ#enable-the-web-server-to-cache-artwork-what-does-it-mean)
* [**Native playback mode**, steps to locate files.](FAQ#native-playback-mode-steps-to-locate-files)
___
### I can't see the latest update for Emby for Kodi?
**Try this first.**  
Kodi add-ons > open the sidebar > Check for updates. I don't recommend updating straight from the add-on's information dialog, it is not reliable.

![](https://i.imgur.com/Fg8Ptb9.png)  
**If it fails.**  
Ensure you are on the latest version of the [Emby repository](http://kodi.emby.media/) (stable or beta). Repeat the step above.

### When Kodi starts, I do not see the latest content updates?  
Make sure you have the [Kodi companion](kodi-companion) server plugin installed. If not, you can update the libraries via opening or launching Emby for Kodi > Manage libraries > Update libraries.

### My pictures do not display correctly?
Access your pictures via picture add-ons > Emby for Kodi.

### I upgraded from Krypton to Leia and now playback doesn't work?
There was a change to the path system for add-on playback mode in Leia. Please reset your local database and playback will work again.

### Enable the web server to cache artwork. What does it mean?
Under Kodi settings > service > control > Allow remote control via HTTP > Enable. You may need to switch the port to a random one to enable the web server.

## Native playback mode, steps to locate files.

### Try this first.
Under Kodi settings > file manager > Add source > Browse > Add network location.  
The server name should reflect what is in Emby. Restart Kodi.  

**Locate the server name with your Emby libraries paths**  
The server name is SERVERNAME or the IP address.
```
\\SERVERNAME\PATH\TO\
\\192.168.0.100\PATH\TO\
```
![](https://i.imgur.com/FXszVEL.png)

### Troubleshoot using Add-on playback mode.
With add-on playback mode, playback works out of the box. Emby can provide the file to Kodi, working around path issues. 

1. Reset your local database.
2. Select add-on playback during the setup.
3. Optional: Troubleshoot true direct play, in the add-on settings > playback > Disable Force HTTP.

Since the path is retrieved right before playback starts, you can try different things to achieve direct play without needing to reset your database.

Once you find a working solution to achieve true direct play (look at the Kodi logs to confirm), you can switch back to native playback mode (reset your local database again) and Kodi should be able to locate your files.

### Tips that can help.
* **Server name or IP address**  
Using the IP address is preferred. Name resolution is not always supported. Modify the [optional network path](https://github.com/MediaBrowser/Wiki/wiki/Optional-Network-Paths) in Emby.