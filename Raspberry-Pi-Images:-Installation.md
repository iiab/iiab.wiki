## Installing RPI-IMAGER

#### Introduction -- Windows, macOS, Linux

Each of the three major Operating Systems has standard methods of adding programs.  The Raspberry Pi Foundation has developed a package they call **rpi-imager** for each of these Operating Systems.  This page explains the steps that are similar in some respects, but also particular to each OS.

For each of the systems, after the normal install process, you can create a file, with the proper contents for your OS, placed in the correct place, which adds the IIAB images to the ones made available by the Raspberry Pi Foundation.

The first steps are the same for each system:
   
1. Open the browser you normally use.
2. Click on https://www.raspberrypi.com/software/
3. Download the package for your OS.
4. The downloads usually go into a predefined place.  But you don't usually need to know where it is, because most browsers offer a "Open in File Manager" (or "Finder") drop-down option.
 
#### Windows

1. In File Manager, double-click on the downloaded **rpi-image.exe** file.  This will start the install process.
2. On my Windows 10 machine, after doing the install process, there is a new **rpi-imager** icon in the Start menu.
3. The easiest way to use the rpi-imager with IIAB images is to open a command prompt and paste the following into it and then press enter (make sure you include the quotes):
```
   "C:\Program Files (x86)\Raspberry Pi Imager\rpi-imager.exe" --repo http://iiab.io/fast.json
```
4. This cut and paste to the command line is great for exploration, but it requires finding this page again to do the cut and paste whenever you want an IIAB image.  There are easier ways:

    1. Put the above command in an "iiab-imager.bat" or "iiab-imager.cmd" file, and you can navigate to it in File Explorer and double click it.
    2. Another approach is to pin rpi-imager to the task bar and then edit the icon adding the "--repo ..." clause.
    3. If you put your **iiab-imager.bat** or .cmd file in C:\Windows, which is always in your path, you only need to type "iiab-imager" at the command prompt (get a command prompt by clicking the Start menu > Run, then type "cmd" -- or click on Command / Command Prompt in your Start menu).
    4. Success is verified when you see the big red rpi-imager window appears: click on "OS", and you should see an "IIAB" menu at the top of the list.

#### Linux
 
1. Open a terminal.  Depending on the flavor of Linux, try "Applications" -> "System" -> "Terminal".
2. Use the APT package manager:
``` 
   cd ~/Downloads
   apt install ./rpi-imager
```
3. On my Ubuntu machine, this placed the **rpi-imager** in /usr/bin/rpi-imager.  This directory is usually in the path for the operating system.  This means that you can type **rpi-imager** located in any directory, and it will start up.
4. But we are going to put a little shell script into /usr/local/sbin/ which calls **rpi-imager** with a parameter which adds the IIAB menu items to the ones supplied by the Raspberry Pi Foundation.
5. Use the text editor that your are familiar with to create a /usr/local/sbin/iiab-imager with the following contents -- (make the file executable "sudo chmod 755 /usr/local/sbin/iiab-imager"):
```
   #!/bin/bash
   # start up the rpi-imager and specify a root repo

   /usr/bin/rpi-imager --repo http://iiab.io/fast.json
```
6. Test your script.  Type ```iiab-imager```, and click on **OS**.  Success is indicated if the top menu item is an IIAB item.

#### macOS

1. Open the downloaded ```imager.dmg``` in **Finder** by double clicking on it.
2. In the Mac world, dragging the rpi-imager into the **Applications** folder is the normal step.
3. Execute the following lines by cutting and pasting into a terminal window (on my Mac the **Terminal.app** is in the Applications/utilities folder -- (then make the file executable "sudo chmod 755 /usr/local/bin/iiab-imager").
```
   sudo echo "open /Applications/Raspberry\ Pi\ Imager.app/ --args --repo http://iiab.io/fast.json" > /usr/local/bin/iiab-imager
```
4. If you are wanting to use imager frequently, I find it convenient to drag the **Terminal.app** to the task bar so that it is easily available.
5. In the terminal, you will need to type ```iiab-imager```.

#### How it Works

**_[Old explanation from 2020, but this explains how we got here:]_**

There are 3 .json files that make this work.  They are...

- [images.json](http://iiab.me/images.json) (sourced from [os_list_imagingutility.json](https://github.com/iiab/iiab-factory/blob/master/box/rpi/iiab-imager/os_list_imagingutility.json))

...and its 2 "child" .json files:

- [os_list_imagingutility_iiab_subitems.json](https://github.com/iiab/iiab-factory/blob/master/box/rpi/iiab-imager/os_list_imagingutility_iiab_subitems.json)
- [os_list_imagingutility_iiab_experimental.json](https://github.com/iiab/iiab-factory/blob/master/box/rpi/iiab-imager/os_list_imagingutility_iiab_experimental.json)

The "parent" (images.json, sourced from os_list_imagingutility.json) only needs to be re-generated if the Raspberry Pi Foundation publishes new images.

The two "child" .json files must be re-generated every time IIAB publishes a new image, using techniques outlined here: (e.g. this happens every few of months, typically soon after an IIAB release)

- https://github.com/iiab/iiab/issues/2446
- https://github.com/iiab/iiab/issues/3060 _[December 2021 simplification]_
- https://github.com/iiab/iiab-factory/pull/113
- https://github.com/iiab/iiab-factory/pull/199 _[December 2021 simplification]_
- https://github.com/iiab/iiab-factory/tree/master/box/rpi/iiab-imager
- https://downloads.raspberrypi.org/os_list_imagingutility.json _[Last modified 2021-05-28]_
- https://downloads.raspberrypi.org/os_list_imagingutility_v2.json _[Last modified 2021-12-02]_