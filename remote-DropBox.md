This will show you how to configure a _RCLONE_ remote to _DropBox_.

The original documentation by _RCLONE_ can be found here: [[https://rclone.org/dropbox/]]

## What you will need

* _RCLONE_ installed on your RetroPie
* SSH access to your RetroPie (you want to be able to copy and paste to your RetroPie)
* another computer with Internet access
* _RCLONE_ binaries for your computer -> [[https://rclone.org/downloads/]]

## Within RCLONE CONFIG on your RetroPie

Start _RCLONE_'s configuration via
```bash
rclone config
```

Create a _New remote_ --> _n_

[[[images/remote-DropBox/remote-DropBox_01-th.jpg]]](images/remote-DropBox/remote-DropBox_01.jpg)

Name that 'remote' _retropie_ (in lower case)

[[[images/remote-DropBox/remote-DropBox_02-th.jpg]]](images/remote-DropBox/remote-DropBox_02.jpg)

Enter either _7_ or _dropbox_ as your selection

[[[images/remote-DropBox/remote-DropBox_03-th.jpg]]](images/remote-DropBox/remote-DropBox_03.jpg)

Leave the _client_id_ blank

[[[images/remote-DropBox/remote-DropBox_04-th.jpg]]](images/remote-DropBox/remote-DropBox_04.jpg)

Leave the _client_secret_ blank

[[[images/remote-DropBox/remote-DropBox_05-th.jpg]]](images/remote-DropBox/remote-DropBox_05.jpg)

Do not use auto config --> _n_

[[[images/remote-DropBox/remote-DropBox_06-th.jpg]]](images/remote-DropBox/remote-DropBox_06.jpg)

_RCLONE CONFIG_ now asks your for an authorization string

[[[images/remote-DropBox/remote-DropBox_07-th.jpg]]](images/remote-DropBox/remote-DropBox_07.jpg)

## Do these steps on your other computer now

Download the _RCLONE_ binaries for your computer now

[[[images/remote-DropBox/remote-DropBox_08-th.jpg]]](images/remote-DropBox/remote-DropBox_08.jpg)

Still in your browser, navigate to [[https://www.dropbox.com]]. Log in if you haven't already done so

[[[images/remote-DropBox/remote-DropBox_09-th.jpg]]](images/remote-DropBox/remote-DropBox_09.jpg)

Unzip the downloaded file (I'm using Win10 64bit here, so I downloaded Windows / AMD64 - 64 Bit), navigate to the extracted directory using _CMD_ or _PowerShell_

[[[images/remote-DropBox/remote-DropBox_10-th.jpg]]](images/remote-DropBox/remote-DropBox_10.jpg)

Enter the command _RCLONE CONFIG_ on your RetroPie asked you to
```cmd
.\rclone authorize "dropbox"
```

[[[images/remote-DropBox/remote-DropBox_11-th.jpg]]](images/remote-DropBox/remote-DropBox_11.jpg)

A new tab in your browser will appear, asking you to authorize _rclone_ to access your DropBox. 

[[[images/remote-DropBox/remote-DropBox_12-th.jpg]]](images/remote-DropBox/remote-DropBox_12.jpg)

Upon accepting that, the authorization code will appear in the CMD window

[[[images/remote-DropBox/remote-DropBox_13-th.jpg]]](images/remote-DropBox/remote-DropBox_13.jpg)

Copy that authorization code, beginning with '{"access_token":...' and ending with '..."expiry":"0001-01-01T00:00:00Z"}'. 

[[[images/remote-DropBox/remote-DropBox_14-th.jpg]]](images/remote-DropBox/remote-DropBox_14.jpg)

***ATTENTION***

Do ***not*** distribute this token as it gives ANYONE FULL ACCESS to your _DropBox_! You can revoke that token, though. Head to [[https://www.dropbox.com/account/connected_apps]] and remove 'rclone' there.

## Back on your RetroPie

Paste that authorization into the console and hit ENTER

[[[images/remote-DropBox/remote-DropBox_15-th.jpg]]](images/remote-DropBox/remote-DropBox_15.jpg)

You'll see a summary of the new 'remote' now. Confirm these settings now --> _y_

[[[images/remote-DropBox/remote-DropBox_16-th.jpg]]](images/remote-DropBox/remote-DropBox_16.jpg)

You can quit _RCLONE CONFIG_ now --> _q_

[[[images/remote-DropBox/remote-DropBox_17-th.jpg]]](images/remote-DropBox/remote-DropBox_17.jpg)