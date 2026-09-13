# IIAB Images for Raspberry Pi

[Raspberry Pi Imager](https://www.raspberrypi.com/software/) (March 2020 [blog post](https://www.raspberrypi.com/news/raspberry-pi-imager-imaging-utility/)) makes it incredibly easy to install [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org/) on a Raspberry Pi.

_Use it to download an IIAB image <!--([archive](https://archive.org/search.php?query=iiab%20.img&sort=-publicdate))--> directly to your microSD card &mdash; that you'll later insert and run in your Raspberry Pi &mdash; **It's That Easy!**_

(Alternatively if you want to configure IIAB software very deliberately upfront, <!--that's intensively QA'd for [CI/CD](https://en.wikipedia.org/wiki/CI/CD),--> please instead use the 1-line installer at [download.iiab.io](https://download.iiab.io), and check out IIAB's _NEW_ [Technical Contributors Guide](https://github.com/iiab/iiab/wiki/Technical-Contributors-Guide).)

## Install an IIAB Image

**_NEW WAY: (starting in 2026)_**

**Please use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to install an IIAB image from the "Assets" section within the most recent [IIAB 8.3](https://github.com/iiab/iiab/wiki/IIAB-8.3-Release-Notes) pre-release here: https://github.com/iiab/iiab/releases**

**_OLD WAY: (prior to 2026)_**

To install [IIAB 8.1 Preview 3](https://github.com/iiab/iiab/releases) from 2023-09-30:

1. [Install Raspberry Pi Imager](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Installation) onto your favorite Windows, macOS, or Linux computer.

2. _If your computer doesn't have a slot for SD cards, put your microSD card in a [microSD card reader](https://www.amazon.com/Best-Sellers-Computers-Accessories-Computer-Memory-Card-Readers/zgbs/pc/516872) (typically $10)._

3. Run **`rpi-imager --repo https://iiab.io/fast.json`**  <!--(or use an equivalent shortcut, that works with your OS, per IIAB's [Install Raspberry Pi Imager](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Installation) doc) then:-->

   1. Click **CHOOSE OS** to pick an IIAB image.  <!--2. Pick 1 of the 3 choices in the table below.-->

      See [IIAB Image Choices](#iiab-image-choices) (table below) if you want more details on each image.

   2. Click **CHOOSE STORAGE** to specify which microSD card it should write to.

   3. Click **NEXT** and confirm to begin!

4. After the image has been written onto the microSD card &mdash; eject and remove the card from your Windows, macOS, or Linux computer.

5. Insert the microSD card into any recent model Raspberry Pi and turn it on!

   _If you chose **Raspberry Pi OS with desktop** and have a screen attached, a browser should open automatically in about two minutes, showing your IIAB home page: http://box.lan_

<!--Additional tips below (Steps 5. to 8. especially) if this is your first time!-->

<!--## Detailed Instructions <!--Steps to Install an Image on a Raspberry Pi-->

<!--1. Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on any laptop or desktop (that has many GB of free disk space, to unzip images!)  See also the [detailed installation instructions for each OS.](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Installation)-->


<!--3. Run `rpi-imager --repo https://iiab.io/fast.json` or an equivalent shortcut, e.g. **iiab-imager** on a Mac.-->  <!--(OPTIONAL: use your OS to create an equivalent shortcut, and name it **iiab-imager**).-->  <!--This puts installable IIAB images into the **CHOOSE OS** selection list.-->

<!--    1. Click **CHOOSE OS** (to select an installable IIAB image), then **CHOOSE SD CARD** (to select your microSD card), and finally **WRITE**.

    2. Or, if you don't see the IIAB image you want, there's an option at the bottom of the **CHOOSE OS** menu to write a custom image:

        1. First download the IIAB image zip file you want (there is a search function at Archive.org that can be extremely useful).

        2. Click **CHOOSE OS**, then scroll down to **Use custom** at the bottom, to select the `.zip`, `.img` or similar ISO-like file that you downloaded.

4. Put the completed microSD card in your Raspberry Pi, then turn it on.-->


6. Use a laptop to connect to WiFi network **Internet in a Box**.

7. Open your laptop's browser to: http://box.lan

   If the above doesn't work, try: http://10.10.10.10 <!-- (or http://172.18.96.1, if image pre-dates July 2022) -->

8. If your laptop is a Mac or Linux, run the command `ssh iiab-admin@box.lan` to log in to the Raspberry Pi.

   - The username is `iiab-admin` and the password is `g0adm1n`

   - If your laptop is Windows, install an ssh program (like [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)) to do the same thing (log in to `box.lan`).

<!--8. Run `sudo su -` to become root.-->

9. To change your iiab-admin password on the Raspberry Pi, run the command: `passwd`

<!--9. If you also want a root password, run:

   ```
   sudo passwd root
   ```-->

10. The root filesystem will expand to use your full microSD card or HDD/SSD drive (this can take several minutes!) _but you may need to reboot Raspberry Pi OS to make this happen._  <sub><sub>[PR #3336](https://github.com/iiab/iiab/pull/3336)</sub></sub>

11. Finally, use IIAB's browser-based **Admin Console** to [add content](https://wiki.iiab.io/go/FAQ#How_do_I_customize_my_Internet-in-a-Box_home_page%3F) for your school or community!

## IIAB Image Choices

Optional reading: [Which OS should I use with IIAB, on my Raspberry Pi?](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Features) <!--Image Choices: [For more information — Which Image is for Me?]-->

| OS | [IIAB Apps](https://wiki.iiab.io/go/FAQ#What_services_%28IIAB_apps%29_are_suggested_during_installation%3F) | Size | MAX WI-FI CLIENTS ([OS's are changing](https://github.com/iiab/iiab/issues/823#issuecomment-662285202) their [Wi-Fi firmwares](https://github.com/raspberrypi/firmware/issues/1403); see [#3482](https://github.com/iiab/iiab/pull/3482) and [raspberrypi/linux#3010](https://github.com/raspberrypi/linux/issues/3010)) | Features |
| :--- | :--- | :--- | :--- | :--- |
| Raspberry Pi OS with desktop ([64-bit](https://www.raspberrypi.com/news/raspberry-pi-os-64-bit/)) | MEDIUM | ? 3.2G&nbsp;.xz (13G&nbsp;.img) | 32 on Raspberry Pi 400<br>19-32 on Raspberry Pi 3 B+, 4, 5, 500<br>10-30 on Raspberry Pi Zero W, Zero 2 W & 3 | Graphical Desktop easier for beginners.  ["48% faster"](https://www.phoronix.com/scan.php?page=article&item=raspberrypi-32bit-64bit&num=1) than 32-bit OS.  64-bit OS also allows Calibre e-book tools {[calibredb](https://manual.calibre-ebook.com/generated/en/calibredb.html), [ebook-convert}](https://manual.calibre-ebook.com/generated/en/ebook-convert.html). |
| Raspberry Pi OS Lite ([64-bit](https://www.raspberrypi.com/news/raspberry-pi-os-64-bit/)) | SMALL | ? 1.4G&nbsp;.xz (7.2G&nbsp;.img) | 32 on Raspberry Pi 400<br>19-32 on Raspberry Pi 3 B+, 4, 5, 500<br>10-30 on Raspberry Pi Zero W, Zero 2 W & 3 | Uses less RAM and SD card (headless).  ["48% faster"](https://www.phoronix.com/scan.php?page=article&item=raspberrypi-32bit-64bit&num=1) than 32-bit OS, e.g. for the new 64-bit Pi Zero 2 W (but monitor your 512MB RAM!) |
| Raspberry Pi OS Lite ([64-bit](https://www.raspberrypi.com/news/raspberry-pi-os-64-bit/)) | [TINY](https://github.com/iiab/iiab/blob/master/vars/local_vars_tiny.yml) | ? 0.9G&nbsp;.xz (5.0G&nbsp;.img) | 32 on Raspberry Pi 400<br>19-32 on Raspberry Pi 3 B+, 4, 5, 500<br>10-30 on Raspberry Pi Zero W, Zero 2 W & 3 | Uses less RAM and SD card (headless).  ["48% faster"](https://www.phoronix.com/scan.php?page=article&item=raspberrypi-32bit-64bit&num=1) than 32-bit OS, e.g. for the new 64-bit Pi Zero 2 W (but monitor your 512MB RAM!) <!-- Medical Edition.  32-bit OS (headless) so it works in the original 32-bit Pi Zero W. --> |
<!--| <strike>Experimental</strike> | <strike>Ubuntu 20.04</strike> | <strike>Server</strike> | <strike>64</strike> | <strike>SMALL</strike> | <strike>7.3 GB</strike> | <strike>15 (RPi 3 B+ & 4) or 28 (RPi Zero W & 3) <br><br> _Ubuntu 19.10.1 USED TO OFFER 32 (RPi 3 B+ & 4) or 28 (RPi Zero W & 3)_</strike> | <strike>No</strike> | <strike>USED TO BE ~10% Faster (64-bit)</strike> |-->

_As of January 2026, also consider this [2.4 GB image](https://archive.org/details/iiab-8.3-260118-raspios-trixie-64-starter-g1ac1f65.img) relating to what's shipped by the [Wikipedia Store](https://store.wikimedia.org/products/internet-in-a-box)._