How to setup RCLONE_SCRIPT

## OPTIONAL but recommended: Configure access via SSH

Look at this wiki page to get access to RetroPie's console via SSH

## Starting the installer

First, download the installer script by entering 
```bash
wget -N -P ~/scripts/rclone_script https://raw.githubusercontent.com/Jandalf81/rclone_script/master/rclone_script-install.sh;
``` 
into the console or into the SSH terminal.

[[[images/installer/installer_02-th.jpg]]](images/installer/installer_02.jpg)

If you are curious what exactly that script does, you can look into it via
```bash
nano ~/scripts/rclone_script/rclone_script-install.sh
``` 

Next, make that script executable:
```bash
chmod +x ~/scripts/rclone_script/rclone_script-install.sh
``` 

[[[images/installer/installer_03-th.jpg]]](images/installer/installer_03.jpg)

Now, start the script:
```bash
~/scripts/rclone_script/rclone_script-install.sh
```

[[[images/installer/installer_04-th.jpg]]](images/installer/installer_04.jpg)