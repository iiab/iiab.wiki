# Which OS should I use with IIAB, on my Raspberry Pi?

**_APOLOGIES THIS PAGE IS A BIT STALE AS [OS'S ARE CHANGING](https://github.com/iiab/iiab/issues/823) THEIR [WIFI FIRMWARES](https://github.com/raspberrypi/firmware/issues/1403) RECENTLY!_**

**_UPDATES EMERGING @ https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images:-Summary_**

**_THIS PAGE SHOULD BE REFINED FOR 2022!_**

## Raspberry Pi OS Lite
 
### Pros

1. Best for low-powered hardware like the Raspberry Pi Zero W.
2. Small Size.  Allows more content to be installed on your microSD card.
3. IIAB does not compete for memory that might otherwise be used by a Graphical User Interface (GUI).
4. Raspberry Pi OS supplies a text mode configuration utility (raspi-config) which simplifies many tasks.

### Cons

1. Configuration of operating system requires more knowledge, and more text editing, to set up some of the services.
2. No Desktop.  Most computer users are familiar with the Desktop supplied by Windows, Mac, or Linux operating systems.
3. New users will find it more difficult to explore what Raspberry Pi OS offers without a GUI and menus.
4. If used on a Raspberry Pi Zero W or Zero 2 W, the lower hardware performance might limit the number of clients.

## Raspberry Pi OS with desktop

### Pros

1. The GUI and menuing system showcase the services and functions of the Raspberry Pi OS.
2. Skills learned on other Operating Systems transfer more easily during IIAB setup.
3. There is a wide selection of programs which permit using this image as a stand alone computer.  The image is dual-purpose, as both a client and as a server.
4. RealVNC has apparently licensed their remote desktop server to Raspberry Pi Foundation.  This version of the VNC server provides a WiFi remote GUI connection.  It lets clients authenticate via regular Linux user/password credentials which greatly simplifies server security.
5. As a first trial run, this image greatly simplifies setting up a Raspberry Pi, and trying IIAB.  It eliminates the need for separate purchase of a monitor, keyboard, mouse, and the miscellaneous video cables &mdash; assuming that a VNC viewer can be installed on the laptop or desktop used to download images and copy them to the microSD card.

### Cons

1. Compared with the Lite image (4GB), it uses more than twice as much microSD card (11GB).
2. The GUI uses about 200KB of memory.  This was more of an issue with early Raspberry Pi's that had 256MB or 512MB, compared with the Raspberry Pi 4 which comes with 1GB, 2GB, 4GB or 8GB of memory.
3. If used as a teacher's computer at the front of the classroom, it's use as a regular computer might might unintentionally contribute to less reliable server performance for the whole classroom.
<!--4. The Raspberry Pi 3 has been verified to function with 24 WiFi clients, but on Raspberry Pi 3 B+ and Raspberry Pi 4 the limit appears to be 18 connections.-->

## Ubuntu on Raspberry Pi

### Pros

1. More clients -- Ubuntu has been verified to support 32 simultaneous WiFi clients.  _[at least that was true with Ubuntu 19.10; BEWARE this is likely no longer true with Ubuntu 20.04 !]_
2. The 64-bit Operating system appears to be about 15 percent faster.

### Cons

1. The ease of use of Raspberry Pi OS, advanced by the continuous refinement and feedback from "11 million users" is not available.  The best example of this is the lack of ```raspi-config``` which permits easy refinement of a downloaded image in either text and graphical mode.
