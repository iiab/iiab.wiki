# Install Raspberry Pi Imager

If you want to quickly install [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org/) onto a Raspberry Pi, please start by reading [IIAB Images for Raspberry Pi](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Summary).

(The instructions below supplement the above, if you need help installing Raspberry Pi Imager.)

## Instructions &mdash; Windows, Linux or macOS

<!--Each of the three major Operating Systems has standard methods of adding programs.  The Raspberry Pi Foundation has developed a package they call **rpi-imager** for each of these Operating Systems.  This page explains the steps that are similar in some respects, but also particular to each OS.

For each of the systems, after the normal install process, you can create a file, with the proper contents for your OS, placed in the correct place, which adds the IIAB images to the ones made available by the Raspberry Pi Foundation.-->

On Windows, Ubuntu for x86, or macOS:
   
1. Browse to: https://www.raspberrypi.com/software/
2. Download **Raspberry Pi Imager** for your OS.
3. Open the downloaded file and install it.  <!--The downloads usually go into a predefined place.  But you don't usually need to know where it is, because most browsers offer a "Open in File Manager" (or "Finder") drop-down option.-->
4. _Raspberry Pi Imager needs to be run in a special way &mdash; so that you can write IIAB onto a microSD card &mdash; please follow the precise instructions below for your OS!_

On **Raspberry Pi OS with desktop**, the above browser/downloading steps aren't necessary: _proceed to the [Linux](#Linux) section below._
 
### Windows

1. In File Manager, double-click the downloaded file (e.g. **imager-1.9.0.exe**) to install it.
2. **Raspberry Pi Imager** should now be in your Windows Start menu.  _However you need to launch it in a different way — so proceed to Step 3._  <!--On my Windows 10 machine, after doing the install process, there is a new-->
3. <!--The easiest way to use the rpi-imager with IIAB images is to open a command prompt and paste the following into it and then press Enter-->Run this command:
   ```
   rpi-imager --repo http://iiab.io/fast.json
   ```

   If the above fails, try this: (make sure to include the quotes!)
   ```
   "C:\Program Files (x86)\Raspberry Pi Imager\rpi-imager.exe" --repo http://iiab.io/fast.json
   ```
<!--4. This cut and paste to the command line is great for exploration, but it requires finding this page again to do the cut and paste whenever you want an IIAB image.  There are easier ways:

    1. Put the above command in an "iiab-imager.bat" or "iiab-imager.cmd" file, and you can navigate to it in File Explorer and double click it.
    2. Another approach is to pin rpi-imager to the task bar and then edit the icon adding the "--repo ..." clause.
    3. If you put your **iiab-imager.bat** or .cmd file in C:\Windows, which is always in your path, you only need to type "iiab-imager" at the command prompt (get a command prompt by clicking the Start menu > Run, then type "cmd" -- or click on Command / Command Prompt in your Start menu).
    4. Success is verified when you see the big red rpi-imager window appears: click on "OS", and you should see an "IIAB" menu at the top of the list.-->

### Linux
 
1. Open a command-line **Terminal**.  <!--Depending on your flavor of Linux, try **Applications** -> **System** -> **Terminal**.-->
2. If your OS is **Raspberry Pi OS with desktop**, run `sudo apt install rpi-imager` (this will install or upgrade **Raspberry Pi Imager**).  Proceed to Step 4.
3. If your OS is Ubuntu for x86 (Desktop version), then [download](https://github.com/raspberrypi/rpi-imager/releases/download/v1.9.0/Raspberry_Pi_Imager-1.9.0-x86_64.AppImage) and run:
   ```
   ./Raspberry_Pi_Imager-1.9.0-x86_64.AppImage    # ADJUST VERSION NUMBER AS NECESSARY!
   ```
4. Arrange for it to be installed at **/usr/bin/rpi-imager** (create a symlink if absolutely necessary).
5. Run this command:
   ```
   sudo rpi-imager --repo http://iiab.io/fast.json
   ```
<!--  This directory is usually already in your path.  That means that you can type **rpi-imager** located in any directory, and it will start up.
5. But we are going to put a little shell script into /usr/local/sbin/ which calls **rpi-imager** with a parameter which adds the IIAB menu items to the ones supplied by the Raspberry Pi Foundation.
6. Use the text editor that your are familiar with to create a /usr/local/sbin/iiab-imager with the following contents -- (make the file executable "sudo chmod 755 /usr/local/sbin/iiab-imager"):
   ```
   #!/bin/bash
   # start up the rpi-imager and specify a root repo

   /usr/bin/rpi-imager --repo http://iiab.io/fast.json
   ```
7. Test your script.  Type ```iiab-imager```, and click on **OS**.  Success is indicated if the top menu item is an IIAB item.-->

### macOS

1. Open the downloaded file (e.g. ```Raspberry.Pi.Imager-1.9.0.dmg```) in **Finder** by double clicking on it.
2. Drag **rpi-imager** into the **Applications** folder (macOS convention).
3. Run these 2 commands in a **Terminal** window: (BACKGROUND: **Terminal.app** should be in **Applications > Utilities** &mdash; if you want to use it often, drag Terminal.app to the menu bar at the top of your screen)
   ```
   sudo echo "open /Applications/Raspberry\ Pi\ Imager.app/ --args --repo http://iiab.io/fast.json" > /usr/local/bin/iiab-imager
   sudo chmod 755 /usr/local/bin/iiab-imager
   ```
4. Open a **Terminal** and run this command: `iiab-imager`

## How it Works

**_[Obsolete explanation from mid-2020...explains how we got here:]_**

There are 3 .json files that make this work.  They are...

- [images.json](http://iiab.me/images.json) (sourced from [os_list_imagingutility.json](https://github.com/iiab/iiab-factory/blob/master/box/rpi/iiab-imager/os_list_imagingutility.json))

...and its 2 "child" .json files:

- [os_list_imagingutility_iiab_subitems.json](https://github.com/iiab/iiab-factory/blob/master/box/rpi/iiab-imager/os_list_imagingutility_iiab_subitems.json)
- [os_list_imagingutility_iiab_experimental.json](https://github.com/iiab/iiab-factory/blob/master/box/rpi/iiab-imager/os_list_imagingutility_iiab_experimental.json)

The "parent" (images.json, sourced from os_list_imagingutility.json) only needs to be re-generated if the Raspberry Pi Foundation publishes new images.

The two "child" .json files must be re-generated every time IIAB publishes a new image, using techniques outlined here: (e.g. this happens every few of months, typically soon after an IIAB release)

- [#2446](https://github.com/iiab/iiab/issues/2446)
- PR [iiab/iiab-factory#113](https://github.com/iiab/iiab-factory/pull/113)
- [github.com/iiab/iiab-factory/tree/master/box/rpi/iiab-imager/](https://github.com/iiab/iiab-factory/tree/master/box/rpi/iiab-imager/)

**_[Dec 2021 / Feb 2022...simplification:]_**

- [#3060](https://github.com/iiab/iiab/issues/3060)
- PR [iiab/iiab-factory#199](https://github.com/iiab/iiab-factory/pull/199)
- PR [iiab/iiab-factory#206](https://github.com/iiab/iiab-factory/pull/206)
- [github.com/iiab/iiab-factory/tree/master/box/rpi/](https://github.com/iiab/iiab-factory/tree/master/box/rpi/)
- [downloads.raspberrypi.org/os_list_imagingutility.json](https://downloads.raspberrypi.org/os_list_imagingutility.json) [Last modified 2021-05-28]
- [downloads.raspberrypi.org/os_list_imagingutility_v2.json](https://downloads.raspberrypi.org/os_list_imagingutility_v2.json) [Last modified 2021-02-03]
- [downloads.raspberrypi.org/os_list_imagingutility_v3.json](https://downloads.raspberrypi.org/os_list_imagingutility_v3.json) [Last modified 2021-02-03]