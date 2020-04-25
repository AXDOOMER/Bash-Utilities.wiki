```
#!/bin/bash

# run this script once after the system is installed

function must_be_root {
	echo "Please run this as root!"
	exit
}

# check if user is root
[ "$UID" -eq 0 ] || must_be_root

# enable more packages
sed -i 's/main/main contrib non-free/g' /etc/apt/sources.list

# update package list
apt update

# install basic packages
apt install -y sudo htop iotop curl wget pluma dosbox chocolate-doom gimp viewnior

# install more packages
apt install -y gnome-system-monitor gnome-disk-utility baobab vlc mpv ffmpeg

# remove unwanted packagse
apt remove -y exfalso parole quodlibet

# add user "ax to sudo group
/usr/sbin/usermod -a -G sudo ax

# add sbin to path
export PATH=$PATH:/usr/sbin
```