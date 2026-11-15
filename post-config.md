# Post configurations
This page is intended to install the essential packages and configuration after the Arch Linux installation.

## User setup
```
useradd -m -g wheel gcao
passwd gcao
# Other commands
useradd, userdel, groupadd, groupdel
```
## Add user to sudoers
```
vim /etc/sudoers
# Uncomment "%wheel ALL=(ALL) ALL"
```
## Install X windows
```
pacman -S xorg-server xorg-xinit
```
## Install git, openssh, wget
```
pacman -S git openssh wget
```
## Copy config files from my Github repo
```
# move to user "gcao"
su gcao
pwd
mkdir ~/Projects
git clone https://github.com/gqcao/arch_setup.git
cp .bashrc .vimrc .xinitrc ~/
reboot
```
## Install windows manager
### dwm, dwmblocks, st
```
git clone https://github.com/gqcao/suckless.git
```
Walk through `suckless-setup.md` for the installation.
### dmenu
```
sudo pacman -S dmenu
```
### i3-wm
```
pacman -S i3-wm i3blocks rxvt-unicode
```
## Install Ranger
```
wget https://ranger.github.io/ranger-stable.tar.gz
cd ~/tools/
tar xvf ranger-stable.tar.gz
```
## Fonts
### Show icons in dwmblocks
```
pacman -S woff2-font-awesome noto-fonts-emoji
```
### Install fonts including Chinese
```
pacman -S noto-fonts noto-fonts-cjk
```
### List all installed fonts
```
fc-list | less
```
## gimp
```
pacman -S gimp           # Problem with gsfonts in urxvt and i3blocks
pacman -S ttf-dejavu     # Gives an alternative dependency
```
## Chinese inputs
### fcitx
```
wget https://archive.archlinux.org/packages/f/fcitx/fcitx-4.2.9.9-5-x86_64.pkg.tar.zst
sudo pacman -U fcitx-4.2.9.9-5-x86_64.pkg.tar.zst
```
### fcitx-configtool
```
wget https://archive.archlinux.org/packages/f/fcitx-configtool/fcitx-configtool-0.4.10-5-x86_64.pkg.tar.zst
sudo pacman -U fcitx-configtool-0.4.10-5-x86_64.pkg.tar.zst
```
### fcitx-googlepinyin
```
wget https://archive.archlinux.org/packages/f/fcitx-googlepinyin/fcitx-googlepinyin-0.1.6-8-x86_64.pkg.tar.zst
sudo pacman -U fcitx-googlepinyin-0.1.6-8-x86_64.pkg.tar.zst
```
## Linux Sound System
```
# The package contains the alsamixer and amixer utilities
sudo pacman -S alsa-utils
```
### Umute the sound card
```
## Use amixer
amixer sset Master unmute
amixer sset Speaker unmute
amixer sset Headphone unmute
# Use alsamixer
alsamixer
```
## Install PulseAudio to show the volume bar
```
sudo pacman -S pulseaudio pulseaudio-alsa pulsemixer
```
## xrandr  
```
sudo pacman -S xorg-xrandr arandr 
```
## Network manager applet on a system tray
```
sudo pacman -S network-manager-applet 
```
### nm-applet says Not authorized to control network
```
# Install polkit
sudo pacman -S polkit
sudo systemctl start polkit

# Add to network group
sudo usermod -G network -a gcao
```
## Visual Effect
```
sudo pacman -S xcompmgr
```
## VPN on network manager
```
pacman -S openconnect networkmanager-openconnect
```
## librewolf
```
pacman -S librewolf
```
### Bypass the portal inside Firefox/LibreWolf to adopt native GTK file dialogs
- Type `about:config` in your LibreWolf or Firefox address bar.
- Search for: `widget.use-xdg-desktop-portal.file-picker`
- Double-click it and change the value from "2" (default/auto) or "1" to "0".

## uv
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```
## Latex
```
sudo pacman -S texlive  # The texlive group contains most TeX Live packages.
```
## Java
### Install `SDKMAN!`
```
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk version
```
### Install JDK 8
Install `SDKMAN!` by following the instructions below.
```
sdk install java 8.0.292-zulu
sdk list
```
### Download and install JabRef
```
wget "https://downloads.sourceforge.net/project/jabref/v1.0%20to%20v2.11.1/2.9.2/JabRef-2.9.2.jar?ts=gAAAAABmL2WjGUVNr-bu21QGT544qGlMn6iQR4eAJjF2OXwBjlpslFlY7Er06pl76F4kaMJ2gRDnRqCFxunOCfNwYUpckjMccg%3D%3D&r=https%3A%2F%2Fsourceforge.net%2Fprojects%2Fjabref%2Ffiles%2Fv1.0%2520to%2520v2.11.1%2F2.9.2%2FJabRef-2.9.2.jar%2Fdownload" -O JabRef-2.9.2.jar
java -jar JabRef-2.9.2.jar
```
### Impersonate another window manager
A problem may occur to show Java applications like JabRef, as JVM hard-coded a list of known of Window Managers while `dvm` is not one of them. One solution is to install `wmname` from `suckless.org`, and then run
```
wmname LG3D
```
## Screenshot
```
sudo pacman -S gnome-screenshot
```
## Bluetooth
### Install necessary *bluez* packages
```
sudo pacman -S bluez bluez-utils
```
### Start the bluetooth service 
```
sudo systemctl start bluetooth
rfkill unblock bluetooth
bluetoothctl power on
```
### Start bluetooth support for the audio
```
sudo pacman -S pulseaudio-bluetooth
pulseaudio -k
pulseaudio --start
```
### Enable bluetooth in RPi
From `/boot/config.txt`, uncomment the corresponding line.

## Update system clock on RPi
```
sudo pacman -S chrony
sudo chronyd   # To start off
```
### Manually set time on RPi
```
timedatectl set-ntp False
timedatectl set-time "2022-11-02 20:30:00"
```
## PDF Viewer
```
sudo pacman -S zathura zathura-pdf-mupdf
```
## Transmission
```
sudo pacman -S transmission-cli
```
## Mount USB
```
sudo pacman -S udisks2
sudo ln -s /run/media /media
sudo pacman -S ntfs-3g   # Old hardrive uses ntfs format
udisksctl mount -b /dev/sdb1
udisksctl unmount -b /dev/sdb1
```
## Phone file transfer
```
sudo pacman -S android-file-transfer
aft-mtp-mount ~/mnt         # Mount
fusermount -u mountpoint    # Unmount
```
## Adjust backlight by keyboard and hotkeys
```
pacman -S acpi acpilight
# reboot and include the user in 'video' group for 'brightness' file to modify its content
The directory of brightness is '/sys/class/backlight/acpi_video0/brightness'
sudo usermod -aG video gcao
```
## miniconda
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

## pandoc
Find the binaries at `https://github.com/jgm/pandoc/releases`

## PDFtk
Find the binaries at `https://gitlab.com/pdftk-java/pdftk/-/releases`

## ffmpeg
- Binary: `ffmpeg-master-latest-linux64-lgpl-shared.tar.xz`
- Url: `https://github.com/BtbN/FFmpeg-Builds/releases`

## urlscan, markitdown
```
uv tool install urlscan
uv tool install markitdown[pdf] --with "numpy<2.4.0"
```

## yt-dlp
- Binary: `yt-dlp`
- Url: `https://github.com/yt-dlp/yt-dlp-nightly-builds/releases`

## jq
- Binary: `jq-linux-amd64`
- Url: `https://github.com/jqlang/jq/releases`
