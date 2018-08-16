This will show you how to configure a _RCLONE_ remote to FTP.

The original documentation by _RCLONE_ can be found here: [[https://rclone.org/ftp/]]

## What you will need

* _RCLONE_ installed on your RetroPie
* SSH access to your RetroPie
* a FTP server
* a user with access to that FTP server

## Within RCLONE CONFIG on your RetroPie

Start _RCLONE_'s configuration via
```bash
rclone config
```

Create a _New remote_ --> _n_

[[[images/remote-FTP/remote-FTP_01-th.jpg]]](images/remote-FTP/remote-FTP_01.jpg)

Name that 'remote' _retropie_ (in lower case)

[[[images/remote-FTP/remote-FTP_02-th.jpg]]](images/remote-FTP/remote-FTP_02.jpg)

Enter either _9_ or _ftp_ as your selection

[[[images/remote-FTP/remote-FTP_03-th.jpg]]](images/remote-FTP/remote-FTP_03.jpg)

Enter the host the FTP server is running on (I used my own NAS in my private network here)

[[[images/remote-FTP/remote-FTP_04-th.jpg]]](images/remote-FTP/remote-FTP_04.jpg)

Enter the user who has access to that FTP server

[[[images/remote-FTP/remote-FTP_05-th.jpg]]](images/remote-FTP/remote-FTP_05.jpg)

Leave the port blank if the FTP server uses port 21, else enter the port

[[[images/remote-FTP/remote-FTP_06-th.jpg]]](images/remote-FTP/remote-FTP_06.jpg)

You want to enter your own password --> _y_

[[[images/remote-FTP/remote-FTP_07-th.jpg]]](images/remote-FTP/remote-FTP_07.jpg)

Enter the password now (it will not be shown, not even asteriskes)

[[[images/remote-FTP/remote-FTP_08-th.jpg]]](images/remote-FTP/remote-FTP_08.jpg)

Cornfirm the password (again, it will not be shown)

[[[images/remote-FTP/remote-FTP_09-th.jpg]]](images/remote-FTP/remote-FTP_09.jpg)

Confirm your input --> _y_

[[[images/remote-FTP/remote-FTP_10-th.jpg]]](images/remote-FTP/remote-FTP_10.jpg)

You can quit _RCLONE CONFIG_ now --> _q_

[[[images/remote-FTP/remote-FTP_11-th.jpg]]](images/remote-FTP/remote-FTP_11.jpg)