[Credit to YaYa](http://www.sudomod.com/forum/viewtopic.php?f=43&t=4258#p46032)

# Remove Samba shares

Launch Retropie config

`sudo ~/RetroPie-Setup/retropie_setup.sh`

1. Choose C : Configuration / tools
1. Choose 828 : Samba
1. Choose 2 : Remove Samba Shares
1. Choose 5 : Remove Samba

# Remove Romservice

Launch Retropie config

`sudo ~/RetroPie-Setup/retropie_setup.sh`

1. Choose C : Configuration / tools
1. Choose 835 : usbromservice
1. Choose 2 : disable usbromservice scripts

# Disable the Pi Status LED

`sudo nano /boot/config.txt`

Add this to the end of the file:

```bash
# Disable Pi Status LED
dtparam=act_led_trigger=none
dtparam=act_led_activelow=on
```

# I/O Scheduler to improve SD performance

`sudo nano /boot/cmdline.txt`

change `elevator=deadline` to `elevator=noop`

# Change swappiness to 1

`sudo nano /etc/sysctl.conf`

Add this to the end of the file:

`vm.swappiness = 1`

# Stop writing last time files were accessed

`sudo nano /etc/fstab`

Add 'noatime' to /boot

## Example

```bash
proc            /proc           proc    defaults          0       0
PARTUUID=3d24ca30-01  /boot           vfat    defaults,noatime,nodiratime       0       2
PARTUUID=3d24ca30-02  /               ext4    defaults,noatime,nodiratime  0       1
# a swapfile is not a swap partition, no line here
#   use  dphys-swapfile swap[on|off]  for that
```

# Mount temp and logs to RAM

`sudo nano /etc/fstab`

Add this to the end of the file:

```bash
tmpfs /var/log tmpfs defaults,size=20m,noatime,nodev,nosuid,mode=1777 0 0
tmpfs /tmp tmpfs defaults,size=10m,noatime,nodev,nosuid,mode=1777 0 0
```

# Setup dummy directories

(referenced from: http://raspberrypi.stackexchange.com/a/14094)

`sudo nano /etc/init.d/prepare-dirs`

Copy and paste the following:

```bash
#!/bin/bash
#
### BEGIN INIT INFO
# Provides: prepare-dirs
# Default-Start: 2 3 4 5
# Default-Stop: 0 1 6
# Required-Start:
# Required-Stop:
# Short-Description: Create needed directories on /var/log/ for tmpfs at startup
# Description: Create needed directories on /var/log/ for tmpfs at startup
### END INIT INFO
# needed Dirs
DIR[0]=/var/log/apt
DIR[1]=/var/log/ConsoleKit
DIR[2]=/var/log/fsck
DIR[3]=/var/log/ntpstats
DIR[4]=/var/log/lastlog
DIR[5]=/var/log/watchdog
DIR[6]=/var/log/proftpd
case "${1:-''}" in
  start)
  typeset -i i=0 max=${#DIR[*]}
  while (( i < max ))
  do
  mkdir ${DIR[$i]}
  chmod 755 ${DIR[$i]}
  i=i+1
  done
  # set rights
  chown www-data.www-data ${DIR[0]}
  ;;
  stop)
  ;;
  restart)
  ;;
  reload|force-reload)
  ;;
  status)
  ;;
  *)
  echo "Usage: $SELF start"
  exit 1
  ;;
esac
```

Activate the script file

```sudo chmod 755 /etc/init.d/prepare-dirs && sudo update-rc.d prepare-dirs defaults 01 99```

# Remove avahi daemon

`sudo apt-get purge avahi-daemon -y`

# Disable Bluetooth

`sudo nano /boot/config.txt`

Add this to the end of the file:

```bash
# Disable Bluetooth
dtoverlay=pi3-disable-bt
```

# Disable Messages and Logo at boot

`sudo nano /boot/cmdline.txt`

1. Replace "console=tty1" by "console=tty3" to redirect boot messages to the third console.
1. Add "logo.nologo" to the end of the line to remove the Raspberry PI logos from displaying

# Disable Rainbow splash at boot

`sudo nano /boot/config.txt`

Add this to the end of the file:

```bash
# Disable Rainbow Splash
disable_splash=1
```
# Disable IPV6

`sudo nano /etc/sysctl.conf`

Add this to the end of the file:

```bash
# Disable IPV6
net.ipv6.conf.all.disable_ipv6 = 1
```

Then run `sudo sysctl -p` for the change to take effect.

# Cleanup unused packages

`sudo apt-get autoremove --purge`

# Optimize cache writes

`sudo nano /etc/sysctl.conf`

```bash
# Fine tune caching
vm.dirty_background_ratio=20
vm.dirty_ratio=40
vm.dirty_writeback_centisecs=12000
vm.dirty_expire_centisecs=12000
```