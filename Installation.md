# Installation

### System requirements  (minimum)

- 64-bit Dual Core CPU
- 1 GB of installed RAM
- 3 GB free drive space

When it comes to installation, you have two options. <br>
Either using the official installation medium and using the automated script within it (recommended for quick VM installs) <be>

<b>or</b> <br>

Downloading the raw system build and installing it manually (recommended for installing on a physical computer that you care about)
## Using the official installation ISO

#### Note about installing IterkoczeOS in a VM
IterkoczeOS is officially tested and supported only in VirtualBox. You can use hypervisors of choice, but for the best experience, it is recommended to use VirtualBox. 

Make sure your VM with IterkoczeOS has the following settings before proceeding with installation <br>
Settings -> System -> Motherboard -> Pointing Device -> USB Tablet <br>
Settings -> Display -> 3D Acceleration = OFF <br>
Settings -> Display -> Graphics Controller -> VBoxVGA <br>
Settings -> General -> Basic -> Version -> Other/Unknown (64-bit) <br>

Download `IterkoczeOS.iso` from [here](https://onedrive.live.com/download?resid=BB120FC63B0CB79F%2111115&authkey=!AOTuYk_mm9_geX0) <br>

After the installer boots, press enter to go to the command prompt. You should see `tc@box:~$`. This means you booted successfully.

![Booted IterkoczeOS installer](https://github.com/Iterkocze-Company/IterkoczeOS/blob/main/figure1.PNG?raw=true)

Now, switch to root. Issue `sudo su` in the command prompt and `cd /`.

(Tip: Every default password in IterkoczeOS is 123)

Run the installation script `./os-install` and follow the instructions provided <br>
After the script has finished installing IterkoczeOS, reboot into your new installation and login using<br>
```
username: user
password: 123
```
You can change the username later

## Manual installation 
If you prefer, you can download the release outside of your installation environment for an offline installation https://onedrive.live.com/download?resid=BB120FC63B0CB79F%2111062&authkey=!ANFgnBZCJ69olfg

You need to have a working Linux environment set up for a manual installation. Whether it be a live CD or your own installation <br>
In this example, I'm using Arch live CD<br>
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
pacman -Sy links
links https://iterkoczeos.xlx.pl
tar -xvpf <system_tarball>
rm <system_tarball>
grub-install --boot-directory=/mnt/boot /dev/XXXX
vim etc/fstab (edit it to your needs)
```

Bind /dev using `mount -v --bind /dev /mnt/dev` <br>
And chroot `chroot /mnt` <br>
Configure the bootloader using `grub-mkconfig -o /boot/grub/grub.cfg` <br>

Network configuration for eth0 is done automatically if you encounter any problems with your Internet connection, diagnose the problem and change your interface in `/etc/sysconfig/ifconfig`
```
ip link a
```