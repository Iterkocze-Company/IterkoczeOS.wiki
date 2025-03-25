# Installation

### System requirements  (minimum)

- 64-bit Dual Core CPU
- 2 GB of RAM
- 3 GB free drive space

When it comes to installation, you have two options. <be>
<p align="center">Either using the official installation medium and using the automated script within it (recommended for quick VM installs)</p> <be>

<p align="center"><b>or</b></p>

<p align="center">Downloading the raw system build and installing it manually<br>(recommended for installing on a physical computer that you care about)</p>

## Using the official installation ISO
*IterkoczeOS is tested and developed in VirtualBox.*

Make sure your VM with IterkoczeOS has the following settings before proceeding with installation <br>
Settings -> System -> Motherboard -> Pointing Device -> USB Tablet <br>
Settings -> Display -> 3D Acceleration = OFF <br>
Settings -> Display -> Graphics Controller -> VBoxVGA <br>
Settings -> General -> Basic -> Version -> Other/Unknown (64-bit) <br>

Download `IterkoczeOS.iso` from [here](https://onedrive.live.com/download?resid=BB120FC63B0CB79F%2111115&authkey=!AOTuYk_mm9_geX0) <br>

After the installer boots, press enter to go to the command prompt. You should see `tc@box:~$`. This means you booted successfully.

> [!WARNING]  
> If you encounter errors about "Not enough memory to boot this image" <br />
> This could mean that your BIOS did not report the correct RAM amount of your computer. <br />
> In this case, before pressing 'enter', type "corepure64 mem=[correct RAM amount]"

![Booted IterkoczeOS installer](https://github.com/Iterkocze-Company/IterkoczeOS/blob/main/img/figure1.PNG?raw=true)

Now, switch to root. Issue `sudo su` in the command prompt and `cd /`.

> [!TIP]  
> Every default password in IterkoczeOS is 123

Run the installation script `./os-install` and follow the instructions provided <br>
After the script has finished installing IterkoczeOS, reboot into your new installation and login using<br>
```
username: user
password: 123
```
You can change the username later

## Manual installation 
If you prefer, you can download the raw system and install it by hand

You can extract it from `IterkoczeOS.iso`. Search for a file named `iterkoczeos.tar.xz`
[instructions on how to extract this file](https://wiki.tinycorelinux.net/doku.php?id=wiki:remastering#unpacking)

You need to have a working Linux environment set up for a manual installation. Whether it be a live CD or your own installation

Boot up/prepare your environment and make sure you have:
- tar and xz
- fdisk
- GRUB
- About 3 GB of free drive space minimum
- About 1 GB of free RAM
- Proper VM settings, if using one

All commands are run as root <br>
Prepare your root partition and if desired, a swap partition using: <br>
```
fdisk /dev/XXX (replace XXX with your device identifier)
n
p
1
<Enter>
<Enter>
a
w

mkfs.ext4 /dev/XXXX (Replace XXXX with your device and partition identifier)
mount /dev/XXXX /mnt
cd /mnt
mv <system_tarball> ./
tar -xvpf <system_tarball>
rm <system_tarball>
grub-install --boot-directory=/mnt/boot /dev/XXXX
vim etc/fstab (edit it to your needs)
```

Bind /dev using `mount -v --bind /dev /mnt/dev` <br>
And chroot `chroot /mnt` <br>
Configure the bootloader using `grub-mkconfig -o /boot/grub/grub.cfg` <be>

## Diagnosing Network Issues 

If using a wireless network, refer to the [[User Guide (Wi-Fi configuration)|User-Guide#wi-fi]]

Network configuration for eth0 is done automatically if you encounter any problems with your Internet connection, diagnose the problem and change your interface in `/etc/sysconfig/ifconfig`
```
ip link a
```
### Wi-Fi
#### Hardware support
If you encounter problems with your WiFi network card, check if your hardware is supported in IterkoczeOS.
You can check the name of your card by running `lspci`
and compare it to the [List of supported hardware ](#)
#### Missing firmware 
You can check if there are any firmware related errors by running `dmseg | grep -i firmware`
#### No kernel drivers
