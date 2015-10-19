Below is a description of the function of each setting for the Emby for Kodi add-on.
 
### Emby
* Primary Server Address: IP or URL to your Emby server. It works for local or remote servers.
* Use Alternate Address: Specify an External IP address for when you are away from home.  Only to be used to point to the same server as the Primary address.  Use in conjunction with "Play from HTTP" option and specify max bitrate to enable transcoding.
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
* Use local paths instead of addon redirect for playback: This will use actual file paths to your media files in the Kodi database instead of pointing to the plugin.  These paths come from the Emby server.  Make sure the Kodi client has access to the same paths used by Emby, or use Path Substitution in the Library options on the server.  There may be some loss of functionality with this method - such as Emby cinema mode, parental access (schedule restrictions).
* Auto add images to the Kodi texture cache: Caches artwork immediately during sync processes. This helps artwork be displayed properly in advanced skins without having to wait for Kodi to update cache in the background.

### Playback
* Network Username: Your username for Samba access on your network - (Samba is the protocol used by Windows file sharing)
* Network Password: Your Network access password.
* Offer delete for watched episodes: After viewing the episode, if this option is enable you will prompted to delete the episode from your Emby library (only if the Emby user is allowed)
* Play from HTTP instead of SMB(Samba): If you are connected to your Emby server remotely, enable this option to Direct Stream.
    * Video Quality: Leave the default value or the highest possible to avoid transcoding.
* Always display subtitles: Otherwise the plugin will use subtitle behavior from Emby server settings.

### Extras
* Disable Enhanced Images: Disable special image treatment such as Emby CoverArt.
* Force CoverArt Ratio:  Enable this option to force the artwork to fit the standard Kodi image aspect ratio (image will be slightly distorted)
* Ignore specials in next episodes: No specials episodes in NextUp

### Advanced
* Log Level: None|Info|Debug Turn on Emby for Kodi diagnostics. Use this to provide us with debug logs. Refer to [How to report a problem](http://emby.media/community/index.php?/topic/17599-how-to-report-a-problem/)
* Suppress server connection message on start-up:  Enable to silence messages about connecting to Emby server.
* Reset Local Kodi DB: This option will wipe your Kodi database clean. You will also have the option to reset your Emby user information if need be.