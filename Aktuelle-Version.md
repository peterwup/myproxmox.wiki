```
# nano /etc/pve/lxc/108.conf
# motioneye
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
lxc.cgroup2.devices.allow: a
lxc.cap.drop:
lxc.cgroup2.devices.allow: c 81:* rwm
lxc.mount.entry: /dev/video10 dev/video0 none bind,optional,create=file
lxc.mount.entry: /dev/video11 dev/video1 none bind,optional,create=file
```

```
# nano /etc/pve/lxc/110.conf
# 3D Drucker
arch: amd64
cores: 1
hostname: octoprint
memory: 1024
net0: name=eth0,bridge=vmbr0,hwaddr=BC:24:11:36:9A:6F,ip=dhcp,type=veth
onboot: 1
ostype: debian
rootfs: local_zfs_sda:subvol-110-disk-0,size=8G
swap: 512
lxc.cgroup2.devices.allow: a
lxc.cap.drop:
lxc.cgroup2.devices.allow: c 81:* rwm
lxc.cgroup2.devices.allow: c 166:* rwm
lxc.mount.entry: /dev/ttyPrusa dev/ttyUSB0 none bind,optional,create=file
lxc.mount.entry: /dev/video20 dev/video0 none bind,optional,create=file
lxc.mount.entry: /dev/video21 dev/video1 none bind,optional,create=file
```
