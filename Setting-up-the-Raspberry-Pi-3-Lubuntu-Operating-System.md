# Lubuntu

For the next steps of this tutorial, we will use a Lubuntu distribution for Rasperry Pi 3. The img file can be downloaded at the following link :
https://ubuntu-pi-flavour-maker.org/download/
The version of the OS (Operating System) while writing this document is Lubuntu 16.04.2.
After downloading the image file, install it on a SD card using the technics of your choice.

# First start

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

# Using AZERTY keyboard

It can happen (all the time?) that even with the correct previous configuration you find yourself with a QWERTY keyboard configuration when the raspberry restarts… 

## Open Panel Preferences

To open panel preferences just do a right click on the bottom Lubuntu bar and select “Add/Remove Panel Items” in the contextual menu.

## Add the Keyboard handler

In the “Panel Preferences” menu, choose the “Panel Applets” tab and select the “+Add” button. Then select the “Keyboard Layout Handler” in the “Add plugin to panel“ window. Once done, you should see an American flag on the right bottom of your screen. It means that you keyboard as an us configuration (qwerty). To change it, do a right click on the flag, and select the “Keyboard Layout Handler Settings” item in the contextual menu. In the “keyboard layout handler” window, unselect the “keep system layouts” item. This should enable the left part of the window. Once enabled, click over the “+Add” button and select French as a new possible keyboard layouts. Now you will be able to change the keyboard configuration. If you do not want the qwerty version (and so the keyboard will be azerty even when rebooting the pi) you can remove the us layout by selecting it and clicking on the “-remove” button. You can now close the window and enjoy the azerty keyboard.

# Connect to eduroam WiFi network

To see all the available wifi network, you can do a left click on the “Indicator applet” (wifi icon on the bottom right). If the eduroam network does not appears in the list, make shure that there is an eduroam network nearby and restart the raspberry.

Once trying to connect to the eduroam network, the “WiFi Network Authentication Required” window should appear. On the “Authentication” item chose “LEAP”. The window should redraw and now you should have to text fields : Username and Password. Just enter your university data (as when connecting to your ent) and this should do the trick, now the raspberry should be connected to eduroam.

# Open a terminal
In the later, we will use the terminal to execute most of our commands. To open a LXTerminal window:
Lubuntu button > System Tools > LXTerminal
You should have a window with the following:

```cmd
ibot@ibot-rasp:~$
```

In the later, to ease the writing, this line will be notified as
```cmd
$
```

## Open a terminal in a directory

When a directory is opened with the File Manager PCManFM (with the graphical user interface), pressing the F4 button will open a Terminal in this directory.

## Adding a terminal to the launch bar
It can be handful to have a terminal shortcut at the left bottom of the screen (with the File Manager, Web Browser shortcuts). To do that, start the Panel Preferences window (right click and add/remove panels items) and select the “Application Launch Bar” in the “Panel Applets/Currently loaded plugins” list. Then click over the “Preferences” button. A new “Application Launch Bar” window should appear. In the “Installed Applications” select “System Tools/LXTerminal” and click on the “+Add” button. Now the green square icon of the Terminal should appear on the bottom left of your screen.

# Activate the SSH service

To be able to remotely be connected to the Raspberry it is needed to enable the ssh service, which is not done by default. To activate the ssh service when the raspberry start, use this command
```cmd
$ sudo update-rc.d ssh enable && invoke-rc.d ssh start
```
and reboot the raspberry
```cmd
$ sudo reboot
```
To test is the ssh service is started, try to connect to the raspberry from the raspberry (useful just for the test, useless otherwise…) with the command:
```cmd
$ ssh ibot@localhost
```
you should have a message asking if you are sure, say yes, and then enter the password (still tobi), and congratulation, you are connected to the raspberry pi…

The good news is that you can do the same thing with an other computer, by changing “localhost” by the raspberry IP address in the command.

## Issues while trying to connect from an other computer

If you are sure that the ssh service is enabled on the raspberry (previous commands) but you can not remotely connect to it, it may be because the computer and the raspberry are not on the same network.

To test if you are on the same network as the raspberry, try to ping the raspberry with the command 
```cmd
$ ping 192.168.0.2
```
with 192.168.0.2 the IP of the raspberry (change with your raspberry IP of course…). This should display several messages like
```cmd
64 bytes from 192.168.0.1: icmp_seq=1 ttl=64 time=0.487 ms
64 bytes from 192.168.0.1: icmp_seq=1 ttl=64 time=0.250 ms
... 
```

otherwise, you need to connect the computer and the raspberry over the same network...

## Finding the Raspberry IP address

To know the raspberry IP address, use the command
```cmd
$ ifconfig
```

This command displays the network configuration of your raspberry.

# Connecting the raspberry to an old screen

It can happened that the Raspberry screen will not show up while connecting the Raspberry to an old screen (with VGA-HDMI converter for instance). To avoid that and have your Raspberry desktop displayed over most of the screens, you can change the hdmi settings by editing the /boot/config.txt file. To do that, open the file in editing mode with nano:
```cmd
$ sudo nano /boot/config.txt
```
and at the end of the file, add the following:
```bash
disable_overscan=0
hdmi_force_hotplug=1
hdmi_group=2
hdmi_drive=2
overscan_left=20
overscan_right=20
overscan_top=20
overscan_bottom=20
```
use Ctrl+X > Y > Enter, to exit and save the modifications.

Note that if you want to modify this file on an other computer (using the sd card), you can find it on the root of the boot partition (and not in the boot folder).

# Using gedit text editor

## Install gedit

When programming using a text editor, I find gedit more friendly than leafdap (the default text editor). To install gedit, enter the command
```cmd
$ sudo apt-get update
$ sudo apt-get install gedit
```
Gedit will use syntactical coloration base on the opened file extension.

## Some useful custom parameters

### Display the line numbers

To activate the line numbers in gedit go to
```
Edit > Preferences > Display line numbers
```

### Insert spaces instead of tabulation

I often rather like to add spaces instead of tabulation when programming. To do that with gedit, go to
```
Edit > Preferences > Editor > Tab width : 4
Edit > Preferences > Editor > Insert spaces instead of tabs
```

### Highlight the current line

To highlight the current line (the line with the cursor), go to
```
Edit > Preferences > Highlight current line
```

### Display white spaces

When programming I also like to display the white spaces (see tabulations, spaces…). To do that with gedit, you need to install gedit plugins by doing
```cmd
$ sudo apt-get update
$ sudo apt-get install gedit-plugins
```
Once the plugins are installed, in gedit, do:
```
Edit > Preferences > Plugins > Draw Spaces
```
Then you should see a gray point for spaces and arrows for tabulations.

# Using the Raspberry Pi3 as a WiFi Access Point

The following steps are from 

https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/

This can be useful if you want to connect to your raspberry without any WiFi router.

## Packages

First you need to install hostpad (package that allows you to use the built in WiFi as an access point), and dnsmasq (a combined DHCP and DNS server that's very easy to configure). To install those packages:
```cmd
$ sudo apt-get update
$ sudo apt-get install dnsmasq hostapd
```
You may need to reboot
```
$ sudo reboot
```
Modification de /etc/network/interface:
```
allow_hotplug wlan0
iface wlan0 inet static
	address 192.168.0.1
	netmask 255.255.0.0
	network 192.168.0.0
	broadcast 192.168.255.255
```
TODO!

Mon /etc/hostapd/hostapd.conf:
```
interface=wlan0
driver=nl80211
ssid=IBOT_BOHORT
hw_mode=g
channel=6
macaddr_acl=0
auth_algs=1
wpa=2
wpa_key_mgmt=WPA-PSK
wpa_passphrase=WIFI_TOBI
rsn_pairwise=CCMP
wpa_pairwise=CCMP
```

Configure dnsmasq

The shipped dnsmasq config file contains a wealth of information on how to use it, but the majority of it is largely redundant for our purposes. I'd advise moving it (rather than deleting it), and creating a new one with
```cmd
$ sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig  
$ sudo nano /etc/dnsmasq.conf  
```

Paste the following into the new file:

```
interface=wlan0      # Use interface wlan0  
listen-address=172.24.1.1 # Explicitly specify the address to listen on  
bind-interfaces      # Bind to the interface to make sure we aren't sending things elsewhere  
server=8.8.8.8       # Forward DNS requests to Google DNS  
domain-needed        # Don't forward short names  
bogus-priv           # Never forward addresses in the non-routed address spaces.  
dhcp-range=172.24.1.50,172.24.1.150,12h # Assign IP addresses between 172.24.1.50 and 172.24.1.150 with a 12 hour lease time  
```

faire un reboot avant!

command pour lancer hostapd
```cmd
$ sudo /usr/sbin/hostapd /etc/hostapd/hostapd.conf
```

## Lancer dès le démarrage

We aren't quite done yet, because we also need to tell hostapd where to look for the config file when it starts up on boot. Open up the default configuration file with sudo nano /etc/default/hostapd and find the line #DAEMON_CONF="" and replace it with DAEMON_CONF="/etc/hostapd/hostapd.conf"

Likewise, run 
```cmd
sudo nano /etc/init.d/hostapd
```
and find the line DAEMON_CONF= and change it to
```
DAEMON_CONF=/etc/hostapd/hostapd.conf
```