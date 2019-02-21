
[![EmbyKodi_Banner](https://i.imgur.com/hx4cx41.png)](https://emby.media/community/index.php?/forum/99-kodi/)

[![Wiki](https://img.shields.io/badge/get%20started-wiki-brightgreen.svg)](https://github.com/MediaBrowser/plugin.video.emby/wiki) 
[![Forums](https://img.shields.io/badge/report%20issues-forums-3960C1.svg)](https://emby.media/community/index.php?/forum/99-kodi/)
[![Donate](https://img.shields.io/badge/donate-kofi-blue.svg)](https://ko-fi.com/A5354BI)
[![Emby](https://img.shields.io/badge/server-emby-52b54b.svg)](https://emby.media/)
___
## How to report a problem 

The Emby community is here to help you. The best way to get help is to **start a new topic** with a **meaninful title** and provide the following information on the [**Emby forums**](https://emby.media/community/index.php?/forum/99-kodi/):

* **The version of the Emby add-on, Emby server and Kodi you are using**
* **A description of the problem you are experiencing.**  
_"it didn't work" or "it crashed" doesn't tell us much._ What exactly happened? If a message was displayed on screen, what was it? Screenshots are helpful in some cases.
* **A log file from the time the issue occured.**  
Only the [Emby add-on logging](Settings#advanced) set to Info is required.

### Important: ***Disable Kodi debug unless specifically requested***.

### Capture the error in log
1. Restart Kodi. This will create a new log. If Kodi crashes, a crash log will also be created.
2. Repeat the actions to recreate the error.
___
## How to post log files
Now that you've enabled debug for the Emby add-on, the error you've captured will be included in your kodi.log file. **Please avoid posting log text directly into the post, use either of the 2 methods below.** You have two options to upload your log:
 
### First Option
Upload using the [Kodi Logfile Uploader](http://forum.kodi.tv/showthread.php?tid=288153) add-on. 
 
**Install and configure the add-on**  
1. Navigate to Add-ons > Get Add-ons > Program Add-ons > Kodi Logfile Uploader
2. Select Kodi Logfile Uploader and click "Install".
 
**Upload your log**
1. From the Home menu, locate Programs.
2. You will see a list of enabled add-ons, select Kodi Logfile Uploader. You will need to wait a few moments for it to upload your file.
3. In your post, include the appropriate links presented in the dialog returned by the add-on.
 
### Second Option
Manually upload your debug log to the forums.
 
If you are using Kodi on Windows, you can normally locate the file here:
```
Main log: \%AppData%\Roaming\Kodi\Kodi.log
Crash log: \%AppData%\Roaming\Kodi\Kodi_stacktrace.log
```
Otherwise, if you are using Kodi on a **different operating system**, check the [Kodi wiki](http://kodi.wiki/view/Log_file/Advanced#Log_files) to find the location of the log file.

If the kodi.log is ***under 10MB***, you can attach it to your post. Alternatively, you can upload your log file to Pastebin, Hastebin or Dropbox and include the link in your post.