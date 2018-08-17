So, what does it look like after installation? 

Pretty much the same like before. You still use EmulationStation to find a ROM to play and start it. What's new is that this triggers _RCLONE_SCRIPT_ which will try to synchronize your savefiles to the configured remote. Also, you'll get notifications from _RCLONE_SCRIPT_ in the upper left corner of the screen. Here's how these look. 

Please note that these examples use a remote to DropBox. If you configured another type of remote, the notifications will reflect that...

Also note that the synchronization takes time. I'm speaking of seconds here, though. I have a 16 MBit connection (real 11 MBit) and use DropBox as a remote. Up- or downloading save files takes about 2 seconds as these are mostly tiny. Save states can be bigger and take more time, naturally. Everything else (actually starting the ROM or returning to EmulationStation) will wait for the synchronization to finish. It will take longer if the remote can not be accessed because _RCLONE_ tries to connect multiple times.

## When starting a ROM

You'll still select a ROM like before

[[[images/in-action/in-action_01-th.jpg]]](images/in-action/in-action_01.jpg)

_RCLONE_SCRIPT_ will try to download files from your configured remote now

`Downloading saves and states from dropbox...` (yellow text)

[[[images/in-action/in-action_02-th.jpg]]](images/in-action/in-action_02.jpg)

On success, you'll be notified

`Downloading saves and states from dropbox... Done` (green text)

[[[images/in-action/in-action_03-th.jpg]]](images/in-action/in-action_03.jpg)

There are cases where there simply is no savefile. Could be because you are playing that specific game for the first time or because the game simply doesn't create saves. In these cases, _RCLONE_SCRIPT_ will tell you it couldn't find any remote files

`Downloading saves and states from dropbox... No remote files found` (yellow text)

[[[images/in-action/in-action_04-th.jpg]]](images/in-action/in-action_04.jpg)

If the configured remote can not be accessed you'll get an error message

`Downloading saves and states from dropbox... ERROR` (red text)

[[[images/in-action/in-action_05-th.jpg]]](images/in-action/in-action_05.jpg)

Please note that you'll also get a notification if you disabled synchronization via _RCLONE_SCRIPT menu_

`!!! Synchronization is currently disabled !!!` (red text)

[[[images/in-action/in-action_06-th.jpg]]](images/in-action/in-action_06.jpg)

## When stopping an ROM

Just exit the ROM to trigger _RCLONE_SCRIPT_

`Uploading saves and states to dropbox...` (yellow text)

[[[images/in-action/in-action_07-th.jpg]]](images/in-action/in-action_07.jpg)

On successful upload you'll be notified

`Uploading saves and states to dropbox... Done` (green text)

[[[images/in-action/in-action_08-th.jpg]]](images/in-action/in-action_08.jpg)

If you played a game which does not create a save file, there simply is nothing to upload

`Uploading saves and states to dropbox... No local files found` (yellow text)

[[[images/in-action/in-action_09-th.jpg]]](images/in-action/in-action_09.jpg)

If the configured remote can not be accessed you'll get an error message

`Uploading saves and states to dropbox... ERROR` (red text)

[[[images/in-action/in-action_10-th.jpg]]](images/in-action/in-action_10.jpg)

Please note that you'll also get a notification if you disabled synchronization via _RCLONE_SCRIPT menu_

`!!! Synchronization is currently disabled !!!` (red text)

[[[images/in-action/in-action_11-th.jpg]]](images/in-action/in-action_11.jpg)