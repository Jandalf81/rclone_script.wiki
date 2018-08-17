## Install RetroArch on Windows

* Download the installer from [[http://www.retroarch.com/?page=platforms]]
* Start the installer, let it do it's thing

## Set up the generic configuration

* Start _RetroArch_
* Configure it to your liking. Here's some settings I always set:
  * `Settings` menu
    * `Video` menu
	  * `Start in Fullscreen Mode` --> ON
	  * `Bilinear Filtering` --> OFF (I like the pixellated look)
	* `Input` menu
	  * `Menu Toggle Gamepad Combo` --> START + SELECT
	* `Directory` menu
	  * `File Browser` --> Set the start directory to my main ROMS directory
* Do not forget to save these settings
  * Navigate back to `Main menu`
  * Open the `Configurations` menu
  * `Save Current Configuration`
  
## Configure the individual cores

Cores are essentially the separate emulators _RetroArch_ uses to play the ROMs. These steps will have to be repeated for each and every core you wish to synchronize! You can have cores on your Windows machine that simply do not use the synchronization and keep their saves local only...

### Install the core

If you just installed _RetroArch_ there will be no cores. You have two options how these can be installed:

1. `Main menu` --> `Load Core` --> `Download Core...`
2. `Main menu` --> `Online Updater` --> `Core Updater`

Either way, search for your emulator of choice and install it from one of these menus. 

### Configure the core

In theory, you can start playing now. But first, we need to tell _RetroArch_ where to look for your save files. Unfortunately, _RetroArch_ only has one setting for the `savefile_directory`. It only allows an absolute path like `D:\RetroArch\saves`. Since we have created system specific save directories, this setting will not work without re-setting it whenever you want to play a ROM from another system...

But there is a solution! We need to create _Core Overrides_. Basically, we can set parameters for each core individually. Whenever a parameter is found in the _Core Overrides_, it will be used, else the default setting will apply.

To create these _Core Overrides_ follow these simple steps:

* Start _RetroArch_
* Open any ROM using the core you wish to configure (`Main menu` --> `Load Content`)
* After the ROM has loaded, open the _RetroArch menu_ (START + SELECT or simply F1)
* You'll land in the `Quick Menu`
* Open the last item there, `Configuration Override Options`
* There, `Save Core Overrides`. This will create a new file in `... / RetroArch / config / <CORE NAME> / <CORE NAME>.cfg`
* Exit _RetroArch_ now
* Open the file you just created with any text editor. If you've followed these steps with the core 'mGBA' the file will be `... / RetroArch / config / mGBA / mGBA.cfg`
* The file should be empty. Add the following lines into it (of course you'll have to enter the real path to your sync'ed files...)
```
savefile_directory = "D:\path\to\savefiles\gba"
savestate_directory = "D:\path\to\savefiles\gba"
```
* Now, when you open the ROM with _RetroArch_, you'll see a notification in the lower left corner `Configuration override loaded`
* You can also check if the paths we set with the _Core Override_ have been applied by looking at `Settings` --> `Directory` --> `Savefile` and `Savestate`

## Actually sync the files with Windows

This one is up to you. _RCLONE_ let's you use a multitude of cloud services and I can not describe each and every way these services interact with your local machine.

# An example

I use DropBox to sync these files, so my _Core Override_ files look like this:
```
savefile_directory = "C:\Users\<MyUserName>\Dropbox\RetroArch\gba"
savestate_directory = "C:\Users\<MyUserName>\Dropbox\RetroArch\gba"
```

The synchronization is done by the official DropBox client. That's all there is to do.

Anytime one of the savefiles in my DropBox are changed, they are automatically synchronized to my computer by the DropBox client. When starting the ROM with _RetroArch_ that savefile will be used (as I have created the _Core override_ files for all of my installed cores). The DropBox client will also synchronize any change back to the cloud automatically.