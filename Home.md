Es gibt 2 Webcams und einen 3D Ducker die an Proxmox angeschlossen sind: 

**lsusb**

```
Bus 001 Device 017: ID 3443:60bb webcamvendor NexiGo N60 FHD Webcam Audio      (für Motioneye)
Bus 001 Device 019: ID 2c99:0002 Prusa Original Prusa i3 MK3                   
Bus 001 Device 020: ID 1b3f:2247 Generalplus Technology Inc. GENERAL WEBCAM    (für Prusa 3D Drucker)
```

**ls -l /dev/ttyA***

```
crw-rw-rw- 1 root dialout 166, 0 May 13 18:08 /dev/ttyACM0
```

**ls -l /dev/video***

```
crw-rw-rw- 1 root video 81, 0 May 13 17:38 /dev/video0
crw-rw-rw- 1 root video 81, 1 May 13 17:38 /dev/video1
crw-rw-rw- 1 root video 81, 2 May 13 17:38 /dev/video2
crw-rw-rw- 1 root video 81, 3 May 13 17:38 /dev/video3
```

**nano /etc/udev/rules.d/99-usb-serial.rules**

```
# Prusa printer used by octoprint
SUBSYSTEM=="tty", ATTRS{idVendor}=="2c99", ATTRS{idProduct}=="0002" SYMLINK+="ttyPrusa", MODE="0666", GROUP="dialout"
```

**nano /etc/udev/rules.d/98-usb-video.rules**

```
# Webcam : Nexio für Motioneye
SUBSYSTEM=="video4linux", ATTRS{idVendor}=="3443", ATTRS{idProduct}=="60bb", ATTR{index}=="0", MODE="0666", GROUP="video", SYMLINK+="video10"
SUBSYSTEM=="video4linux", ATTRS{idVendor}=="3443", ATTRS{idProduct}=="60bb", ATTR{index}=="1", MODE="0666", GROUP="video", SYMLINK+="video11"

# Webcam : Generalplus Prusa
SUBSYSTEM=="video4linux", ATTRS{idVendor}=="1b3f", ATTRS{idProduct}=="2247", ATTR{index}=="0", MODE="0666", GROUP="video", SYMLINK+="video20"
SUBSYSTEM=="video4linux", ATTRS{idVendor}=="1b3f", ATTRS{idProduct}=="2247", ATTR{index}=="1", MODE="0666", GROUP="video", SYMLINK+="video21"
```

**udevadm trigger**
**ls -l /dev/tty* **

```
crw-rw-rw- 1 root dialout 166,  0 May 13 18:08 /dev/ttyACM0
crw------- 1 root root      5,  3 May 13 17:38 /dev/ttyprintk
lrwxrwxrwx 1 root root          7 May 13 17:38 /dev/ttyPrusa -> ttyACM0
```

**ls -l /dev/video***

```
crw-rw-rw- 1 root video 81, 0 May 13 17:38 /dev/video0
crw-rw-rw- 1 root video 81, 1 May 13 17:38 /dev/video1
lrwxrwxrwx 1 root root      6 May 13 17:38 /dev/video10 -> video0
lrwxrwxrwx 1 root root      6 May 13 17:38 /dev/video11 -> video1
crw-rw-rw- 1 root video 81, 2 May 13 17:38 /dev/video2
lrwxrwxrwx 1 root root      6 May 13 17:38 /dev/video20 -> video2
lrwxrwxrwx 1 root root      6 May 13 17:38 /dev/video21 -> video3
crw-rw-rw- 1 root video 81, 3 May 13 17:38 /dev/video3
```

**nano /etc/pve/lxc/108.conf**

```
## Motioneye LXC
arch: amd64
cores: 2
features: nesting=1
hostname: motioneye
memory: 1024
net0: name=eth0,bridge=vmbr0,gw=192.168.0.1,hwaddr=A2:F2:91:77:C9:0F,ip=192.168.100.7/16,type=veth
onboot: 1
ostype: debian
rootfs: local_zfs_sda:subvol-108-disk-0,size=8G
swap: 512
lxc.cap.drop:
lxc.cgroup2.devices.allow: c 81:* rwm
lxc.mount.entry: /dev/video10 dev/video0 none bind,optional,create=file
lxc.mount.entry: /dev/video11 dev/video1 none bind,optional,create=file
```

**nano /etc/pve/lxc/110.conf**

```
#Prusa container
arch: amd64
cores: 1
hostname: octoprint
memory: 1024
net0: name=eth0,bridge=vmbr0,hwaddr=BC:24:11:36:9A:6F,ip=dhcp,type=veth
onboot: 1
ostype: debian
rootfs: local_zfs_sda:subvol-110-disk-0,size=8G
swap: 512
lxc.cap.drop:
lxc.cgroup2.devices.allow: c 166:* rwm
lxc.cgroup2.devices.allow: c 81:* rwm
lxc.mount.entry: /dev/ttyPrusa dev/ttyUSB0 none bind,optional,create=file
lxc.mount.entry: /dev/video20 dev/video0 none bind,optional,create=file
lxc.mount.entry: /dev/video21 dev/video1 none bind,optional,create=file
```

https://man7.org/linux/man-pages/man7/cgroups.7.html
https://www.kernel.org/doc/html/latest/admin-guide/devices.html

**cat /proc/devices**
# Device hirarchie 

Character devices:
 ...
 81 video4linux
 166 ttyACM
 188 ttyUSB
 189 usb_device
 ...

Block devices;
....

https://linuxcontainers.org/lxc/manpages/man5/lxc.container.conf.5.html
https://linuxcontainers.org/lxc/manpages/man1/lxc-cgroup.1.html


# erlaubt dem Kernel den Zugriff auf alle devices
# ab hier macht es nur sinn mit lxc.cgroup2.devices.deny zu arbeiten
lxc.cgroup2.devices.allow: a

#lxc.cgroup2.devices.deny = a
#lxc.cgroup2.devices.allow = c *:* m
#lxc.cgroup2.devices.allow = b *:* m
#lxc.cgroup2.devices.allow = c 1:3 rwm

# drops all capabilities
lxc.cap.drop =




