# Filesystem
`/programs/system` and `/programs/local` - Where bigger, more complex system and user-downloaded programs (using the package manager) are installed. These programs require more than one executable or script file to run. `/programs/system` is reserved for system pre-installed software

`/programs/user` - Not managed by the system or package manager. For personal use, if you wanna install Dwarf Fortress for example

`/programs/data` - Used by certain programs to store their files.

`/usr/*` - Where system pre-installed libraries, docs, programs etc. are. This directory and its subdirectories should not be edited manually.

`/usr/local/*` - Where user installed libraries, docs, programs etc. are 

`/usr/user/` - UNIX directory not managed by the system or package manager. Intended for manually installed programs that were not included with IterkoczeOS or are not in Paka's repository. Items in this directory will have the lowest priority aka if the system needs a library, it searches in `/usr` first, then in `/usr/local` and only if it can't find it in those  directories, it uses whatever is in `/usr/user`

`/var/ui` - Where UI files for GUI programs are stored. So if you want to introduce a dark mode to IterkoczeOS Notepad for example, change it in here. But don't do that, because it is a system directory

`/sources` - Where IterkoczeOS sources should go should you choose to download them

# System user
After installation, there are two accounts intended for use on the system. `root` and `user`.

`user` is throughout this wiki referred to as the system user.

The default password for both of the accounts is `123`

Most actions on the system do not require root privileges and can be done as the system user.