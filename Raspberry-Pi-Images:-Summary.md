# Raspberry Pi Images
Author: George Hunt; Last Updated: Mar 29, 2020

* The Raspberry Pi Foundation has recently announced their [rpi-imager](https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/) which runs on Windows, Mac OS, and Linux. This tool makes getting started with IIAB quick and easy. 

* Once a downloaded image is written to an SD card, and running on a RPi, there are tools for updating to the most recent version, and using IIAB's browser based **Administrative Console** to download content.

### Steps to Install an Image on a RPi
1. Download and install [rpi-imager](https://www.raspberrypi.org/downloads/) on your working laptop or desktop (needs about 50GB of free space). [See detailed installation instructions for each Operating System](../Raspberry-Pi-Images:-Features)

2. Image Choices -- [For more information -- Which Image is for Me?](../Raspberry-Pi-Images:-Features).

| Menu | OS | OS <br>Version | Bits | [IIAB <br>Apps ](http://wiki.laptop.org/go/IIAB/FAQ#What_services_.28IIAB_apps.29_are_suggested_during_installation.3F) | Size | WiFi <br>Clients [APOLOGIES [OS'S ARE CHANGING](https://github.com/iiab/iiab/issues/823) THEIR [WIFI FIRMWARES](https://github.com/raspberrypi/firmware/issues/1403) RECENTLY! THIS INFO SHOULD BE VALIDATED & UPDATED SOON IN JULY 2020!] | GUI | Features                                          |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Released | Raspberry Pi OS | Graphical Desktop | 32 | Medium  | 11.3 GB | 18-24? (formerly 24?) |  Yes  | 18 WiFi clients (RPi 3 B+ and RPi 4), or 24 (RPi 3), GUI may be easier for beginners              |
| Released | Raspberry Pi OS | Lite | 32 | Min  | 4.5 GB | 18-24? (formerly 18?) |  No  | Uses less RAM and SD card|
| Released | Raspberry Pi OS | Lite | 32 | Min  | 3.6 GB | 18-24? (formerly 10?) |  No  | Medical Edition, Designed for Rpi Zero W |
| Experimental | Ubuntu 20.04 | Server | 64 | Min  | 7.3 GB | 18-24? (formerly 32?) |  No  | 10% Faster (64bit) [Ubuntu 19.10 used to support 32 WiFi clients] | 

3. Start the ```rpi-imager``` with this command in a terminal window: **"iiab-imager"**. We have installed the **"iiab-imager"** script which in turn calls ```rpi-imager``` with an additional command line parameter that puts the IIAB images into the top level of the **"CHOOSE OS"** selection list. It is very easy to use:

    1. for most situations, just "CHOSE OS" and "CHOSE SD CARD", and "WRITE".
    2. If you do not see the IIAB image that you would like to load, there is an option at the bottom of the top menu which lets you use the file chooser provided by your Operating System. But it has more steps:
        1. You must download the image zip file (There are custom images listed at the bottom of this page, and in other IIAB documentation. And there is a search function at archive.org).
    (https://www.raspberrypi.org/downloads/raspberry-pi-os/) page.
        2. Click on **Choose OS**, then scroll down to **Use Custom**, and navigate to the downloaded image file.
4. Put the SD card in your RPi, and apply power.
5. Look for the WiFi SSID "Internet in a Box", and associate to it.
6. If it does not automatically open a browser, open your browser and browse to "box.lan".
7. On a Mac or Linux, you can ssh into the rpi with "ssh iiab-admin@box.lan" (using username/password iiab-admin/g0adm1n). On a Windows machine, download and use "putty" to do the same.
8. Use ```sudo su``` to become root.
9. Then change the iiab-admin password with the command ```passwd iiab-admin```, the create a root password with ```passwd```.
