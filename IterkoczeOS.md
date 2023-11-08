# Filesystem
`/programs/system` and `/programs/local` - Where bigger, more complex system and user-downloaded programs (using the package manager) are installed. These programs require more than one executable or script file to run. `/programs/system` is reserved for system pre-installed software

`/usr/*` - Where system pre-installed libraries, docs, programs etc. are. This directory and its subdirectories should not be edited manually, with the exception of `/usr/local`, although it's best to leave it for the IterkoczeOS package manager

`usr/local/*` - Where user installed libraries, docs, programs etc. are 

`/sources` - Where IterkoczeOS sources should go should you choose to download them

# System user
After installation, there are two accounts intended for use on the system. `root` and `user`.

`user` is throughout this wiki referred to as the system user.

The default password for both of the accounts is `123`

Most actions on the system do not require root privileges and can be done as the system user.