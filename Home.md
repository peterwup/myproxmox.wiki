Es gibt 2 Webcams und einen 3D Ducker die an Proxmox angeschlossen sind: 

**lsusb**

```
Bus 001 Device 017: ID 3443:60bb webcamvendor NexiGo N60 FHD Webcam Audio      (für motioneye)
Bus 001 Device 019: ID 2c99:0002 Prusa Original Prusa i3 MK3                   
Bus 001 Device 020: ID 1b3f:2247 Generalplus Technology Inc. GENERAL WEBCAM    (für den 3D Drucker)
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
#Webcam : Fujitsu 
SUBSYSTEM=="video4linux", ATTRS{idVendor}=="3443", ATTRS{idProduct}=="60bb", ATTR{index}=="0", MODE="0666", GROUP="video", SYMLINK+="video10"
SUBSYSTEM=="video4linux", ATTRS{idVendor}=="3443", ATTRS{idProduct}=="60bb", ATTR{index}=="1", MODE="0666", GROUP="video", SYMLINK+="video11"
# Webcam : Prusa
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









