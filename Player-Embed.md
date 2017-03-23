The Bamboo Video Platform offers customizing and embedding a video player in any website.
Creation, customization and management of media and players can be done in the "Media Management" section of your Bamboo account.

To Embed a video player, paste the following code in your website HTML:

    <script type="text/javascript" src="//<BAMBOO_URL>/api/embed2?id=<ENTRY_ID>&uiconf_id=<PLAYER_UICONF_ID>&type=<MEDIA_TYPE>&iid=<ACCOUNT_ID>"></script>

Replace the missing parameters with the following:

* **BAMBOO_URL** - The URL of the Bamboo instance (i.e. _demo.bamboo-video.com_).
* **ENTRY_ID** - The entry ID to play.
* **PLAYER_UICONF_ID** - The player uiConfId.
* **MEDIA_TYPE** - The media type (`entry` for media entries, `playlist` for playlists).
* **ACCOUNT_ID** - The Bamboo account ID.

For embedding a player on social networks like Facebook or Twitter, please refer to [this tutorial on our blog](http://www.panda-os.com/blog/2015/10/embedding-kaltura-videos-social-networks/).

