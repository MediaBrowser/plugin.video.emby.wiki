
[![EmbyKodi_Banner](https://i.imgur.com/hx4cx41.png)](https://emby.media/community/index.php?/forum/99-kodi/)

[![Wiki](https://img.shields.io/badge/get%20started-wiki-brightgreen.svg)](https://github.com/MediaBrowser/plugin.video.emby/wiki) 
[![Forums](https://img.shields.io/badge/report%20issues-forums-3960C1.svg)](https://emby.media/community/index.php?/forum/99-kodi/)
[![Donate](https://img.shields.io/badge/donate-kofi-blue.svg)](https://ko-fi.com/A5354BI)
[![Emby](https://img.shields.io/badge/server-emby-52b54b.svg)](https://emby.media/)
___
## Create a backup

Create a backup of your current emby add-on profile files. This includes your "/addon_data/plugin.video.emby/" folder containing the add-on settings and the following databases: emby.db, MyVideosxx.db, MyMusicxx.db (if music is enabled).

You will need to setup your backup folder before you can backup your files. The option is found in the add-on settings > advanced tab. Once your folder is set, you can proceed accordingly.

![Backupfolder](http://i.imgur.com/wk6N53y.png)

## Restore from a backup

You will need to restore from a same Kodi version backup (i.e. In Kodi Jarvis, restore using a Kodi Jarvis backup). You can re-apply your Emby add-on profile with the [Kodi File Manager](#option-1-kodi-file-manager) or by doing a [Manual restore](#option-2-manual-restore).

### Option 1: Kodi File Manager

Open the Kodi File Manager.

![FileManager](http://i.imgur.com/wSDdNAE.jpg)
![FileManager](http://i.imgur.com/nYNq3mb.jpg)

In the first pane, navigate to your backup folder. In the second pane, enter the "Profile directory".

![AddSource](http://i.imgur.com/9hFstmM.png)

**First copy the Database folder**, followed by addon_data.

![CopyFolder](http://i.imgur.com/dxhitqZ.png)

### Option 2: Manual restore

Exit Kodi. Copy the content of your backup folder into the Kodi "userdata/%profile%/" folder and overwrite the existing files.

## After applying the restore

1. Restart Kodi.
2. Update your libraries via launching Emby for Kodi > Manage libraries. This will bring the database up-to-date with your Emby server.
3. [unavailable at this time] *Optional* / Cache your artwork by launching Emby add-on > cache artwork. This will force all the artwork contained in the database to be cached to Kodi for a better interface experience. The process can take some time depending on the size of the library.