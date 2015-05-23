Below is a description of the function of each setting for the Emby for Kodi add-on.
 
### Emby
* Primary Server Address: IP or URL to your Emby server. It works for local or remote servers.
* Port Number: Port to your Emby server - By default, it is 8096 (HTTP) or 8920 (HTTPS), unless you manually changed it.
* Username: Your Emby username
* Enable HTTPS:
    * ​Verify Host SSL Certificate: This is the same as when you access via browser (bypass the SSL warning). This should be left disabled if you are using a self-signed certificate.
    * Client SSL certificate: Takes .pem certificate. This is not required if you are using a self-signed certificate.
* Device Name: Name displayed in your Emby server. It can be modified if you have multiple Kodi devices, for example.
* Reset login attempts: This option is only to reset your login attempts in Emby for Kodi. If you fail to enter the correct password twice, you can use this option to try again, or simply restart Kodi.

### Sync Options
* Show sync progress on screen: Enable to display a visual dialog when background syncs happen.
* Enable Music Library Sync: Optional, can be enable before or after the initial sync. A Kodi restart is required if you enable the option at a later time.

### Playback
* Network Username: Your username for Samba access on your network - (Samba is the protocol used by Windows file sharing)
* Network Password: Your Network access password.
* Offer delete for watched episodes: After viewing the episode, if this option is enable you will prompted to delete the episode from your Emby library (only if the Emby user is allowed)
* Play from HTTP instead of SMB(Samba): If you are connected to your Emby server remotely, enable this option to Direct Stream.
    * Video Quality: Leave the default value or the highest possible to avoid transcoding.

### Extras
* Disable Enhanced Images: Disable special image treatment such as Emby CoverArt.
* Enable Netflix style next up notification: 

### Advanced
* Log Level: None|Info|Debug Turn on Emby for Kodi diagnostics. Use this to provide us with debug logs. Refer to [How to report a problem](http://emby.media/community/index.php?/topic/17599-how-to-report-a-problem/)
* Suppress server connection message at boot: Enable if you do not want to display the notification when your server is online.
* Reset Local Kodi DB: This option will wipe your Kodi database clean. You will also have the option to reset your Emby user information if need be.