# Raspberry Pi Images

[Raspberry Pi Imager (rpi-imager)](https://www.raspberrypi.com/software/) was introduced in [March 2020](https://www.raspberrypi.com/news/raspberry-pi-imager-imaging-utility/), and makes it incredibly easy to install [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org/) on a Raspberry Pi.

Use it to download an [IIAB image](https://archive.org/search.php?query=iiab%20.img&sort=-publicdate) direct to your microSD card &mdash; that you'll later insert and run in your Raspberry Pi &mdash; _It's That Easy:_

* Start by installing [rpi-imager](https://www.raspberrypi.com/software/) onto your favorite Windows, macOS, or Linux machine.
* Run [rpi-imager --repo http://iiab.io/fast.json](./Raspberry-Pi-Images:-Installation) then:
  * Click **CHOOSE OS** to pick an IIAB image to install.
  * Click **CHOOSE STORAGE** to specify the microSD card it should burn to.
  * Click **WRITE** to burn to the microSD card.
* After the image has been burned onto the microSD card &mdash; eject and remove the card from your Windows, macOS, or Linux machine.
* Insert the microSD card into any recent $35+ Raspberry Pi (Raspberry Pi 3 or higher) and turn it on.
* Finally, use IIAB's browser-based **Admin Console** to [download (i.e. install) content](http://FAQ.IIAB.IO#How_do_I_customize_my_Internet-in-a-Box_home_page.3F) for your school or community.

Additional tips below, if this is your first time!

### Steps to Install an Image on a Raspberry Pi

1. Download and install [rpi-imager](https://www.raspberrypi.com/software/) on any laptop or desktop (needs about 50GB of free space).  See also the [detailed installation instructions for each OS.](./Raspberry-Pi-Images:-Installation)

2. Image Choices: [For more information — Which Image is for Me?](./Raspberry-Pi-Images:-Features)

| Menu | OS | OS <br>Version | Bits | [IIAB <br>Apps ](http://FAQ.IIAB.IO#What_services_.28IIAB_apps.29_are_suggested_during_installation.3F) | Size | Max WiFi Clients [[OS'S ARE CHANGING](https://github.com/iiab/iiab/issues/823) THEIR [WIFI FIRMWARES](https://github.com/raspberrypi/firmware/issues/1403) RECENTLY! INSTALL [IIAB 7.2](https://github.com/iiab/iiab/wiki/IIAB-7.2-Release-Notes) IF YOU WANT 30-32 WIFI CLIENTS.] | GUI | Features                                          |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Released | Raspberry Pi OS | Graphical Desktop | 32 | MEDIUM | 12G (3.5G .zip) | 32 on RPi 3 B+, 4 & 400<br>30 on RPi Zero W, Zero 2 W & 3 | Yes | GUI easier for beginners              |
| Released | Raspberry Pi OS | Lite | 32 | SMALL | 7.8G (1.9G .zip) | 32 on RPi 3 B+, 4 & 400<br>30 on RPi Zero W, Zero 2 W & 3 | No | Uses less RAM and SD card |
| Released | Raspberry Pi OS | Lite | 32 | MEDICAL | 5.2G (1.2G .zip) | 32 on RPi 3 B+, 4 & 400<br>30 on RPi Zero W, Zero 2 W & 3 | No | Medical Edition, designed for RPi Zero W |
| <strike>Experimental</strike> | <strike>Ubuntu 20.04</strike> | <strike>Server</strike> | <strike>64</strike> | <strike>SMALL</strike> | <strike>7.3 GB</strike> | <strike>15 (RPi 3 B+ & 4) or 28 (RPi Zero W & 3) <br><br> _Ubuntu 19.10.1 USED TO OFFER 32 (RPi 3 B+ & 4) or 28 (RPi Zero W & 3)_</strike> | <strike>No</strike> | <strike>USED TO BE ~10% Faster (64-bit)</strike> | 

3. Run **iiab-imager** to start ```rpi-imager```.  (The **iiab-imager** script calls ```rpi-imager``` with an additional command-line parameter, that puts installable IIAB images in the top-level **CHOOSE OS** selection list.)  It is very easy to use:

    1. In most situations, just **CHOOSE OS**, then **CHOOSE SD CARD**, and finally **WRITE**.
    2. If you do not see the IIAB image that you would like to load, there is an option at the bottom of the top menu which lets you use the file chooser provided by your Operating System.  But it has more steps:

        1. You must download the image zip file (There are custom images listed at the bottom of this page, and in other IIAB documentation.  And there is a search function at archive.org).  <!--(https://www.raspberrypi.com/software/operating-systems/) page.-->
        2. Click on **CHOOSE OS**, then scroll down to **Use custom**, and navigate to the downloaded .img (or similar) file.

4. Put the microSD card in your Raspberry Pi, then turn it on.
5. Use a laptop to look for the WiFi SSID "Internet in a Box" and connect to it.
6. Browse to: http://box.lan
7. On a Mac or Linux, you can ssh into the Raspberry Pi with `ssh iiab-admin@box.lan` (using username/password iiab-admin/g0adm1n).  On a Windows machine, download and use [putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) to do the same.
8. Run ```sudo su -``` to become root.
9. Then change the iiab-admin password with the command ```passwd iiab-admin``` &mdash; likewise you can create a root password with: ```passwd root```
