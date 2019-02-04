
[![EmbyKodi_Banner](https://i.imgur.com/hx4cx41.png)](https://emby.media/community/index.php?/forum/99-kodi/)

[![Wiki](https://img.shields.io/badge/get%20started-wiki-brightgreen.svg)](https://github.com/MediaBrowser/plugin.video.emby/wiki) 
[![Forums](https://img.shields.io/badge/report%20issues-forums-3960C1.svg)](https://emby.media/community/index.php?/forum/99-kodi/)
[![Donate](https://img.shields.io/badge/donate-kofi-blue.svg)](https://ko-fi.com/A5354BI)
[![Emby](https://img.shields.io/badge/server-emby-52b54b.svg)](https://emby.media/)
___
## How to use actions  
You can trigger the add-on to do specific actions.

**In python or directly in skin files**:  
`xbmc.executebuiltin('RunPlugin(action)')`  

**In keymaps or skin shortcuts**:  
`RunPlugin(action)`
___
## Available actions
[**Add or remove users from the Emby session**](Add-user-to-Emby-session)  
plugin://plugin.video.emby?mode=adduser

**Add libraries**  
plugin://plugin.video.emby?mode=addlibs

**Update libraries**  
plugin://plugin.video.emby?mode=updatelibs

**Repair libraries**  
plugin://plugin.video.emby?mode=repairlibs

**Remove libraries**  
plugin://plugin.video.emby?mode=removelibs

**Refresh boxsets**  
plugin://plugin.video.emby?mode=refreshboxsets

**Sync themes**  
plugin://plugin.video.emby?mode=thememedia

**Update current server information**  
plugin://plugin.video.emby?mode=updateserver

**Check for patch updates**  
plugin://plugin.video.emby?mode=checkupdate

**Restart Emby for Kodi**  
plugin://plugin.video.emby?mode=restartservice

**Reset your local database**  
plugin://plugin.video.emby?mode=reset