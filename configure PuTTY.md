# What to do when the dialogs are garbled

This is what the dialog should look like:

[Garbled Dialog](images/putty_ncurses_garbled.jpg)

This is what the dialog looks like right now:

[OK Dialog](images/putty_ncurses_ok.jpg)

## Cause

The tool _dialog_ is using _ncurses_. This tool uses different character sets to build the "GUI". When connecting with PuTTY in it's default configuration, _ncurses_ switches to an alternate character set, resulting in garbled dialogs.

## Solutions

There are at least 2 solutions:

1. Configure PuTTY
   * Tell PuTTY to connect with it's own Terminal-type string
   * Window -> Translation -> Remote character set: UTF-8
   * Connections -> Data -> Terminal-type string = "putty"
   * Don't forget to save these changes in your PuTTY session
2. Configure ncurses
   * Tell _ncurses_ not to switch to the alternate character set for the active session: 
   
   `export NCURSES_NO_UTF8_ACS=1`
   * Make BaSh always do this when you connect: 
   
   `echo export NCURSES_NO_UTF8_ACS=1 >> ~/.bashrc`