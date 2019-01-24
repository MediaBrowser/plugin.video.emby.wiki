
[![EmbyKodi_Banner](https://i.imgur.com/hx4cx41.png)](https://emby.media/community/index.php?/forum/99-kodi/)

[![Wiki](https://img.shields.io/badge/get%20started-wiki-brightgreen.svg)](https://github.com/MediaBrowser/plugin.video.emby/wiki) 
[![Forums](https://img.shields.io/badge/report%20issues-forums-3960C1.svg)](https://emby.media/community/index.php?/forum/99-kodi/)
[![Donate](https://img.shields.io/badge/donate-kofi-blue.svg)](https://ko-fi.com/A5354BI)
[![Emby](https://img.shields.io/badge/server-emby-52b54b.svg)](https://emby.media/)
___
## What is Emby for Kodi?
**A whole new way to manage and view your media library.**

The Emby for Kodi add-on combines the best of Kodi - ultra smooth navigation, beautiful UIs and playback of any file under the sun, and Emby - the most powerful open source multi-client media metadata indexer and server. You can now retire your MySQL setup in favor of a more flexible setup.

Synchronize your media on your Emby server to the native Kodi database, browsing your media at full speed, while retaining the ability to use other Kodi add-ons to enhance your experience. In addition, you can use any Kodi skin you'd like!

Click the banner to view Emby for Kodi in action.  

[![Youtube Tutorial](http://i.imgur.com/jdSV7EZ.jpg)](https://youtu.be/IaecDPcXI3I?t=119)  
___
## Table of content

1. [Get started](Home#get-started)
1. [Install Emby for Kodi](Home#install-emby-for-kodi)
___
## Get started
**What you need**

* Currently supports Kodi Krypton, Leia
* The Emby repository (stable, beta or both) which you can obtain with one of the following methods  
    * **Install from zip**: [**Stable**](http://kodi.emby.media/repository.emby.kodi-1.0.3.zip) or [**Beta**](http://kodi.emby.media/repository.beta.emby.kodi-1.0.6.zip)
    * **Sideload**: You can add http://kodi.emby.media as a Kodi source and install the repo directly in Kodi. Find out more [**here**](Emby-Repository)!
* Your Emby server up and running with your media libraries already established under your server dashboard > Library.

**Important notes**
- To achieve direct play, you will need to ensure your Emby library paths point to network paths (e.g: "\\\\server\Media\Movies"). See the [Emby wiki](https://github.com/MediaBrowser/Wiki/wiki/Path%20Substitution) for additional information.
- **The addon is not (and will not be) compatible with the MySQL database replacement in Kodi.** In fact, Emby takes over the point of having a MySQL database because it acts as a "man in the middle" for your entire media library.
- Emby for Kodi is not currently compatible with Kodi's Video Extras addon unless native playback mode is used. **Deactivate Video Extras if content start randomly playing.**

<div align="right">
    <b><a href="#">↥ back to top</a></b>
</div>

___
## Install Emby for Kodi  
_Now the fun begins!_

1. In Kodi > Add-ons > Install from zip the Emby repository downloaded above.
1. Again, from Add-ons > Install from repository > Kodi Emby stable/beta add-ons.
1. Install Emby for Kodi by entering the Kodi Emby repo and selecting Video Add-ons > Emby.

If it gives you an error regarding installing the dependencies, you can find them [**here**](http://kodi.emby.media/Public%20testing/Dependencies/).

**Setup**
1. Once Kodi is running, you will be prompted with the Emby server auto-discovery prompt. Enter you server information or login using Emby connect to see attached servers.
1. If you used Emby connect, skip to the next step. Select your Emby user, enter your password if you have one assigned. For your convenience, if you are connected locally to your server and you have an easy-pin in place, you can use it.
1. Select the [playback method](Settings#sync). Add-on playback is recommended. If you use native playback mode, you will need to ensure Kodi can locate your Emby content. See FAQs for more information.
1. Select the Emby libraries you wish to sync to Kodi. Libraries that are not synced will be available via dynamic listing (traditional Kodi plugin listing). You can add or remove libraries at any time.
1. Once the initial sync is done, your content will be available in Kodi's library. Any content to sync is done automatically in the background and will be processed within seconds.

<div align="right">
    <b><a href="#">↥ back to top</a></b>
</div>

___

### Additional information

Emby for Kodi currently support the following and more: Movies, Boxsets, TV Shows, Music (optional), Music Videos, Home Videos, Pictures, Deletions of movies/episodes (optional), Watched/Resume state. See the list below for more information.

* [Emby for Kodi settings](Emby-for-kodi-settings)
* Choose your Kodi skin
* Emby user views and setting them as home menus
* [Cache your images](http://emby.media/community/index.php?/topic/21706-how-to-precache-images-using-texturecachepy/)
* [Parental control](Parental-control)
* Using Emby Webclient with Kodi
* [Add or remove additional users from Emby session](Add-user-to-Emby-session)

**Important links**

* [Our forums](http://emby.media/community/index.php?/forum/99-kodi/)
* [How to report a problem](http://emby.media/community/index.php?/topic/17599-how-to-report-a-problem/)