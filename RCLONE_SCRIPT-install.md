## OPTIONAL BUT RECOMMENDED: Configure access via SSH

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

## The installer

### Welcome page

You will be greeted by this welcome page explaining the things this script is going to do

[[[images/installer/installer_05-th.jpg]]](images/installer/installer_05.jpg)

### Installer: RCLONE

First, the script will test if _RCLONE_ is installed on your RetroPie. On most RetroPies, this will not be found, so the script will now download the binary of _RCLONE_

[[[images/installer/installer_06-th.jpg]]](images/installer/installer_06.jpg)
[[[images/installer/installer_07-th.jpg]]](images/installer/installer_07.jpg)

Next, the script will check if there's a 'remote' (sync destination) called _retropie_ in _RCLONE_

[[[images/installer/installer_08-th.jpg]]](images/installer/installer_08.jpg)

Of course, that will fail if _RCLONE_ has just been installed, so the script will make you create a new 'remote'

[[[images/installer/installer_09-th.jpg]]](images/installer/installer_09.jpg)
[[[images/installer/installer_10-th.jpg]]](images/installer/installer_10.jpg)

Creating a new 'remote' is explained on these pages:
* [Creating a remote to DropBox](remote-DropBox) 
* TODO: [Creating a remote to DropBox](remote-GoogleDrive) 

### Installer: PNGVIEW

The script will now check if _PNGVIEW_ is installed. Again, on most systems this will not be found, so it's now downloaded in source and then compiled and installed. This step might need some time.

[[[images/installer/installer_11-th.jpg]]](images/installer/installer_11.jpg)
[[[images/installer/installer_12-th.jpg]]](images/installer/installer_12.jpg)
[[[images/installer/installer_13-th.jpg]]](images/installer/installer_13.jpg)

### Installer: IMAGEMAGICK

_IMAGEMAGICK_ is the next tool which will be checked and installed if necessary. Unlike the other tools, _IMAGEMAGICK_ will be installed via _apt-get_, which might take a while.

[[[images/installer/installer_14-th.jpg]]](images/installer/installer_14.jpg)
[[[images/installer/installer_15-th.jpg]]](images/installer/installer_15.jpg)

### Installer: RCLONE_SCRIPT

The script will now download other script files and put them on your RetroPie. A menu item to configure _RCLONE_SCRIPT_ will be created

[[[images/installer/installer_16-th.jpg]]](images/installer/installer_16.jpg)
[[[images/installer/installer_17-th.jpg]]](images/installer/installer_17.jpg)

Next, you have to do something. The script will ask you some questions which you need to answer.

[[[images/installer/installer_18-th.jpg]]](images/installer/installer_18.jpg)

You need to enter a path for your _remote base directory_. This is where your savefiles will be put in your configured 'remote'. I recommend using the default path of 'RetroArch'. You could also enter a subdirectory here. Either way, this directory will later be created by the script if necessary.

[[[images/installer/installer_19-th.jpg]]](images/installer/installer_19.jpg)

Next, you can decide if you want to see notification whenever _RCLONE_SCRIPT_ does anything. I strongly suggest you enable these

[[[images/installer/installer_20-th.jpg]]](images/installer/installer_20.jpg)

### Installer: RUNCOMMAND

_RUNCOMMAND_ is not another tool to be installed, it's a set of scripts. These two scripts are executed by EmulationStation whenever a ROM is started or stopped. These scripts are created or changed so that they call one of the scripts installed in step 4 which in turn starts _RCLONE_ to actually synchronize the save files, creates a PNG-image containing the notification via _IMAGEMAGICK_ and then shows that PNG-image using _PNGVIEW_

[[[images/installer/installer_21-th.jpg]]](images/installer/installer_21.jpg)
[[[images/installer/installer_22-th.jpg]]](images/installer/installer_22.jpg)

### Installer: Local SAVEFILE directory

Next, a new local directory '~/RetroPie/saves' for your savefiles will be created. This is done so the ROMs and their savefiles are separated. I wanted to be sure to not accidentially make you upload copyrighted material (e. g. the ROM) to a cloud serivce as that would be quite illegal. For each system directory in '\~/RetroPie/roms', a new subdirectory inside '\~/RetroPie/saves' will be created. This is where you will have to put any savefiles you might already have

[[[images/installer/installer_23-th.jpg]]](images/installer/installer_23.jpg)
[[[images/installer/installer_24-th.jpg]]](images/installer/installer_24.jpg)

### Installer: Remote SAVEFILE directory

Now, your configured _remote base directory_ (from step 4) will be created if it does not already exist. Also, new subdirectories for each system will be created at the remote destination if necessary

[[[images/installer/installer_25-th.jpg]]](images/installer/installer_25.jpg)
[[[images/installer/installer_26-th.jpg]]](images/installer/installer_26.jpg)

### Installer: Configure RETROARCH

_RetroArch_ is the set of emulators used by RetroPie. Since we just made new directories for the savefiles we need to tell the emulators where these savefiles are from now on. Luckily, RetroPie already has a bunch of configuration files for each system, so the installer script simply writes the new paths into those configuration files

[[[images/installer/installer_27-th.jpg]]](images/installer/installer_27.jpg)

### Installer: Finalizing

In this last step, the settings for _RCLONE_SCRIPT_ will be saved. (I don't know why the status of this last step does not update...Ignore this, please)

[[[images/installer/installer_28-th.jpg]]](images/installer/installer_28.jpg)
[[[images/installer/installer_29-th.jpg]]](images/installer/installer_29.jpg)

### Installer: Summary

That's it, setup is complete! The installer script will show you a summary page, reminding you to move your savefiles manually. After a reboot, everything should be up and running!

[[[images/installer/installer_30-th.jpg]]](images/installer/installer_30.jpg)