# Setting up the Raspberry Pi 3 Lubuntu Operating System

## Lubuntu

For the next steps of this tutorial, we will use a Lubuntu distribution for Rasperry Pi 3. The
img file can be downloaded at the following link :
https://ubuntu-pi-flavour-maker.org/download/
The version of the OS (Operating System) while writing this document is Lubuntu 16.04.2.
After downloading the image file, install it on a SD card using the technique of your choice.

## First start

When running the OS for the first time, a system configuration wizard will show up. Here
are the parameters chosen:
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

It can happen (all the time?) that even with the correct previous configuration you find
yourself with a QWERTY keyboard configuration when the raspberry restarts...

### Open Panel Preferences

To open panel preferences just do a right click on the bottom Lubuntu bar and select
“Add/Remove Panel Items” in the contextual menu.

### Add the Keyboard handler

In the “Panel Preferences” menu, choose the “Panel Applets” tab and select the “+Add”
button. Then select the “Keyboard Layout Handler” in the “Add plugin to panel“ window.
Once done, you should see an American flag on the right bottom of your screen. It means
that you keyboard as an us configuration (qwerty). To change it, do a right click on the flag,
and select the “Keyboard Layout Handler Settings” item in the contextual menu. In the
“keyboard layout handler” window, unselect the “keep system layouts” item. This should
enable the left part of the window. Once enabled, click over the “+Add” button and select French as a new possible keyboard layouts. Now you will be able to change the keyboard
configuration. If you do not want the qwerty version (and so the keyboard will be azerty
even when rebooting the pi) you can remove the us layout by selecting it and clicking on
the “-remove” button. You can now close the window and enjoy the azerty keyboard.