# Connecting To a Network 
## Ethernet
## Wi-Fi
#### WPA
switch to root using `su`.

First, you'll need to obtain the SSID of the network you'd like to connect to.

`iw wlan0 | egrep "signal|SSID"`

This command will display a list of network SSIDs and their signals in your range.

Next, you will have to make a configuration file. This file will be used at the IterkoczeOS startup to connect you to that network automatically

`wpa_passphrase <SSID> <PASSWORD> > /etc/sysconfig/wpa_supplicant-wlan0.conf`

After that, IterkoczeOS will connect you to this network at startup. You can reboot your system or connect to the network now using 

`ifdown wlan0 && ifup wlan0`

