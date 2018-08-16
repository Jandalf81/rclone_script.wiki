This will show you how to configure a _RCLONE_ remote to _Google Drive_.

The original documentation by _RCLONE_ can be found here: [[https://rclone.org/drive/]]

## What you will need

* _RCLONE_ installed on your RetroPie
* SSH access to your RetroPie (you want to be able to copy and paste to your RetroPie)
* another computer with Internet access

## Within RCLONE CONFIG on your RetroPie

Start _RCLONE_'s configuration via
```bash
rclone config
```

Create a _New remote_ --> n

[[[images/remote-GoogleDrive/remote-GoogleDrive_01-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_01.jpg)

Name that 'remote' _retropie_ (in lower case)

[[[images/remote-GoogleDrive/remote-GoogleDrive_02-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_02.jpg)

Enter either _11_ or _drive_ as your selection

[[[images/remote-GoogleDrive/remote-GoogleDrive_03-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_03.jpg)

Leave the _client_id_ blank

[[[images/remote-GoogleDrive/remote-GoogleDrive_04-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_04.jpg)

Leave the _client_secret_ blank

[[[images/remote-GoogleDrive/remote-GoogleDrive_05-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_05.jpg)

Choose the scope of access for _rclone_. It needs 'Full access' to actually do anything, so enter either _1_ or _drive_

[[[images/remote-GoogleDrive/remote-GoogleDrive_06-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_06.jpg)

Leave the _root folder ID_ blank. (This could be used to limit _RCLONE_'s access to a pre-defined folder on _Google Drive_)

[[[images/remote-GoogleDrive/remote-GoogleDrive_07-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_07.jpg)

Leave the _Service Account credentials JSON file path_ empty

[[[images/remote-GoogleDrive/remote-GoogleDrive_08-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_08.jpg)

Do not _use auto config_ --> _n_

[[[images/remote-GoogleDrive/remote-GoogleDrive_09-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_09.jpg)

Copy the link from the command line

[[[images/remote-GoogleDrive/remote-GoogleDrive_10-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_10.jpg)

## Follow these steps on your computer now

Open a browser, log into _Google Drive_ (or any other Google product)

[[[images/remote-GoogleDrive/remote-GoogleDrive_11-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_11.jpg)

Open a new tab, paste the link _RCLONE CONFIG_ gave you

[[[images/remote-GoogleDrive/remote-GoogleDrive_12-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_12.jpg)

Confirm your account

[[[images/remote-GoogleDrive/remote-GoogleDrive_13-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_13.jpg)

Authorize _rclone_ to access your _Google Drive_

[[[images/remote-GoogleDrive/remote-GoogleDrive_14-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_14.jpg)

Copy the code from _Google Drive_

[[[images/remote-GoogleDrive/remote-GoogleDrive_15-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_15.jpg)

***ATTENTION***

Do ***not*** distribute this token as it gives ANYONE FULL ACCESS to your _Google Drive_! You can revoke that token, though. Head to [[https://myaccount.google.com/permissions]] and remove 'rclone' there.

## Back on your RetroPie

Paste the code into the console and hit Enter

[[[images/remote-GoogleDrive/remote-GoogleDrive_16-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_16.jpg)

Do not configure this as a team drive --> _n_

[[[images/remote-GoogleDrive/remote-GoogleDrive_17-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_17.jpg)

You'll see a summary of the new 'remote' now. Confirm these settings now --> _y_

[[[images/remote-GoogleDrive/remote-GoogleDrive_18-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_18.jpg)

You can quit _RCLONE CONFIG_ now --> _q_

[[[images/remote-GoogleDrive/remote-GoogleDrive_19-th.jpg]]](images/remote-GoogleDrive/remote-GoogleDrive_19.jpg)