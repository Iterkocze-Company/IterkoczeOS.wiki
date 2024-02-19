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

#### No password

If the network you are connecting to isn't password protected, create `/etc/sysconfig/wpa_supplicant-wlan0.conf` with the following content
```
network={
  ssid="<SSID>"
  key_mgmt=NONE
}
```

#### Troubleshooting

Keep in mind, that not every network card is supported by IterkoczeOS and some might have missing firmware. You can check for any error messages sent by the kernel `dmesg | grep -i firmware`. This command will output any kernel messages related to firmware. If you notice that firmware for your device is missing, you can message me and request for it to be added in the next release, or install it yourself from [here](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/tree/)

If you decide to send me a request, please include the full name of your device as reported by the kernel. Download the `pciutils` package using `paka package -D pciutils` and run `lspci`.


