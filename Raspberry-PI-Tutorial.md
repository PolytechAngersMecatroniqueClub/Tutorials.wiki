# Setting up the Raspberry Pi 3 Lubuntu Operating System

## Lubuntu

For the next steps of this tutorial, we will use a Lubuntu distribution for Rasperry Pi 3. The img file can be downloaded at the following link :
https://ubuntu-pi-flavour-maker.org/download/
The version of the OS (Operating System) while writing this document is Lubuntu 16.04.2.
After downloading the image file, install it on a SD card using the technics of your choice.

## First start

When running the OS for the first time, a system configuration wizard will show up. Here are the parameters chosen:
* Welcome > English
* Wireless > I don’t want to connect to a wi-fi network right now
* Where are you? > Paris
* Keyboard layout > French > alternative
* Who are you? > name > IBOT
   - computer’s name > ibot-rasp
   - username > ibot
   - password > tobi
   - log in automatically
Then the system should start its installation.

Once its done, you should see the Lubuntu desktop : the OS is installed for your raspberry.

## Using AZERTY keyboard

It can happen (all the time?) that even with the correct previous configuration you find yourself with a QWERTY keyboard configuration when the raspberry restarts… 

### Open Panel Preferences

To open panel preferences just do a right click on the bottom Lubuntu bar and select “Add/Remove Panel Items” in the contextual menu.

### Add the Keyboard handler

In the “Panel Preferences” menu, choose the “Panel Applets” tab and select the “+Add” button. Then select the “Keyboard Layout Handler” in the “Add plugin to panel“ window. Once done, you should see an American flag on the right bottom of your screen. It means that you keyboard as an us configuration (qwerty). To change it, do a right click on the flag, and select the “Keyboard Layout Handler Settings” item in the contextual menu. In the “keyboard layout handler” window, unselect the “keep system layouts” item. This should enable the left part of the window. Once enabled, click over the “+Add” button and select French as a new possible keyboard layouts. Now you will be able to change the keyboard configuration. If you do not want the qwerty version (and so the keyboard will be azerty even when rebooting the pi) you can remove the us layout by selecting it and clicking on the “-remove” button. You can now close the window and enjoy the azerty keyboard.

### Connect to eduroam WiFi network
To see all the available wifi network, you can do a left click on the “Indicator applet” (wifi icon on the bottom right). If the eduroam network does not appears in the list, make shure that there is an eduroam network nearby and restart the raspberry.

Once trying to connect to the eduroam network, the “WiFi Network Authentication Required” window should appear. On the “Authentication” item chose “LEAP”. The window should redraw and now you should have to text fields : Username and Password. Just enter your university data (as when connecting to your ent) and this should do the trick, now the raspberry should be connected to eduroam.

## Open a terminal
In the later, we will use the terminal to execute most of our commands. To open a LXTerminal window:
Lubuntu button > System Tools > LXTerminal
You should have a window with the following:

> ibot@ibot-rasp:~$ $

In the later, to ease the writing, this line will be notified as

> $

### Open a terminal in a directory

When a directory is opened with the File Manager PCManFM (with the graphical user interface), pressing the F4 button will open a Terminal in this directory.

### Adding a terminal to the launch bar
It can be handful to have a terminal shortcut at the left bottom of the screen (with the File Manager, Web Browser shortcuts). To do that, start the Panel Preferences window (right click and add/remove panels items) and select the “Application Launch Bar” in the “Panel Applets/Currently loaded plugins” list. Then click over the “Preferences” button. A new “Application Launch Bar” window should appear. In the “Installed Applications” select “System Tools/LXTerminal” and click on the “+Add” button. Now the green square icon of the Terminal should appear on the bottom left of your screen.