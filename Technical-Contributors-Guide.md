### **_A small compassionate act enlarges the scope of community - Mary Anne Radmacher_**
<!--## **_Tolerance is the first principle of community; it is the spirit which conserves the best that all men think. - Helen Keller_**-->

# Technical Contributors Guide

This document is a step-by-step guide on how to install and get to know Internet-in-a-Box (IIAB) software.  <!--The guide describes how to download packages, install software, and so on.-->  We encourage all potential contributors to use this guide to try out IIAB!

Some parts of this document are taken from the previous [IIAB Contributors Guide](https://github.com/iiab/iiab/wiki/IIAB-Contributors-Guide).

# Table of Contents <needs to be edited>
1. [Before You Begin](#technical-contributors-guide)
2. [Requirements](#hammer-requirements)
3. [Getting started](#construction_worker-getting-started)
   1. [Install IIAB on Raspberry Pi](#install-iiab-on-raspberry-pi)
   2. [Install IIAB on Linux Mint](#install-iiab-on-linux-mint-or-another-linux-os-with-a-graphical-desktop-)
   3. [Install IIAB on a Virtual Machine](#install-iiab-on-a-virtual-machine-headless-mode)
   4. [Notes on Ansible](#ansible)
4. [Debugging](#debugging)
5. [Contributing](#contributing)
6. [Show Support](#show-your-support)
7. [Acknowledgements](#acknowledgements)

## Before You Begin

[Internet-in-a-Box (IIAB)](http://internet-in-a-box.org) runs on various GNU/Linux operating systems such as [Raspberry Pi OS, Ubuntu, Debian, Linux Mint](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems) &mdash; and possibly also other Linux distros if you [invest the effort](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems)!

You can install IIAB on x86_64 PCs/laptops and Raspberry Pi 3, 3 B+, 4 or 400.  Or you can use a VirtualBox VM (Virtual Machine), e.g. for testing purposes.  Using Docker containers however, is not recommended, as our [Ansible](#ansible) provisioning requires low-level access to the operating system.

Finally, running IIAB on the [$10 Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/) or the [$15 Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) is also possible, if you transfer a working IIAB (microSD card) built in a Raspberry Pi 3, 3 B+, 4 or 400.

Please check out [FAQ.IIAB.IO](http://FAQ.IIAB.IO) and the HOW-TO videos on Internet-in-a-Box's [YouTube channel](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g).  You might also want to review Internet-in-a-Box's [upcoming milestones](https://github.com/iiab/iiab/milestones) on GitHub.

Before you install IIAB: please refer to the [hardware section of our FAQ](http://FAQ.IIAB.IO#What_hardware_should_I_use.3F) page for memory, storage, and network requirements for your platform.  Also, note that downloading content might take a long time on slower Internet connections.

To begin, most all implementers should use IIAB's 1-line installer at: http://download.iiab.io

If you're a more advanced developer, you can also consider [building Internet-in-a-Box from scratch](https://github.com/iiab/iiab/wiki/IIAB-Installation#do-everything-from-scratch).

## :hammer: Requirements

* A recent $35+ Raspberry Pi, or a fresh x86-64 laptop/PC/Virtual Machine (VM)
* A recent version of Ubuntu, Debian, Linux Mint or Raspberry Pi OS
* Any Text Editor (e.g. [nano](https://www.nano-editor.org/))
<!--* Linux Terminal-->

## :construction_worker: Getting Started

### Install IIAB on Raspberry Pi

1. Install [Raspberry Pi OS](https://www.raspberrypi.com/software/) using the [most recent 32-bit image](https://www.raspberrypi.com/software/operating-systems/).
2. Connect your Raspberry Pi to your home network, using Ethernet or WiFi.
3. Figure out your Raspberry Pi's IP Address (on your home network).  Typically this is 192.168.0.x &mdash; use Raspberry Pi's official ["How to Find your IP Address"](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) instructions or these [additional tips](https://www.raspberrypistarterkits.com/how-to/find-raspberry-pi-ip-address/).
3. To connect remotely, open a terminal and run `ssh pi@192.168.your.ip`
4. Open a Terminal and run that one line command `curl d.iiab.io/install.txt | sudo bash`
5. Follow the on-screen instructions carefully!  Read ["What services (IIAB apps) are suggested during installation?"](http://FAQ.IIAB.IO#What_services_.28IIAB_apps.29_are_suggested_during_installation.3F) if you want to know more about (1) MIN-sized, (2) MEDIUM-sized and (3) BIG-sized IIAB installs.
6. Once the installation is done run `sudo iiab` it will prompt you for a new password. You Might nned to run that command several times, until it completes.
7. If you want to customize your IIAB you can run the following command `sudo nano /etc/iiab/local_vars.yml`
8. Once completely done open a web browser and type `localhost` to access your IIAB. Explore and [install content](http://FAQ.IIAB.IO#How_do_I_customize_my_Internet-in-a-Box_home_page.3F) onto your IIAB!


### Install IIAB on Linux Mint (or another Linux OS with a graphical desktop) <needs to be edited>

1. Start with a computer with the OS of your choice [recent version of Ubuntu, Debian, or Mint)] installed.
2. Open a Terminal to run all the commands below.
   1. Make sure you are online.  To verify, run: `ping mit.edu`
   2. If `curl` is not installed in the VM (e.g. if you chose the Debian OS) then run: `sudo apt install curl`
   3. Run this to install IIAB: `curl d.iiab.io/install.txt | sudo bash`
   4. Follow the on-screen instructions carefully!  Read ["What services (IIAB apps) are suggested during installation?"](http://FAQ.IIAB.IO#What_services_.28IIAB_apps.29_are_suggested_during_installation.3F) if you want to know more about (1) MIN-sized, (2) MEDIUM-sized and (3) BIG-sized IIAB installs.
   6. It might take 10 minutes, or it might take 100 minutes, depending on CPU/bandwidth/disk and how you configured [/etc/iiab/local_vars.yml](http://FAQ.IIAB.IO#What_is_local_vars.yml_and_how_do_I_customize_it.3F)
   7. You might need to run `sudo iiab` several times, until it completes.
   8. When you eventually see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", photograph the instructions to obtain your [IIAB's IP Address](https://github.com/iiab/iiab-factory/blob/f37bfd994bd9b4cc2c12470736e7ee3cc6f41380/iiab#L502-L534) great tricks.  Raspberry Pi's official ["How to Find your IP Address"](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) instructions can also be extremely useful.
   9. Reboot the VM by running: `sudo reboot`
3. Browse to your OS's IP address (or try `http://box.lan`).  Explore and [install content](http://FAQ.IIAB.IO#How_do_I_customize_my_Internet-in-a-Box_home_page.3F) onto your IIAB!


### Install IIAB on a Virtual Machine (headless mode)

1. Download and install [VirtualBox](https://www.virtualbox.org/wiki/Downloads).  Whether your host OS is Windows, Mac or Linux, the steps are nearly identical.
2. Download and install a Virtual Machine (VM) that contains a [recent version of Ubuntu, Debian, or Mint)](https://github.com/iiab/iiab/wiki/IIAB-Platforms) from the [Linux Images website](https://www.linuxvmimages.com/).  Or, if you've created your own VM by freshly install an appropriate OS:
   - Use VirtualBox to set the VM's Network -> Adapter 1 -> Enabled Network Adapter -> **Attached to: Bridged Adapter**, so that other devices in your home/office will be able to browse this IIAB (as the final step below).
   - Use VirtualBox to set the VM's System -> Processor -> **Processor(s): 2** if you want your VM to reboot more reliably.
3. Use VirtualBox to turn on (boot up) the VM.
4. Open a Terminal in the running VM, to run all the commands below.
   1. Make sure the VM in online.  To verify, run: `ping mit.edu`
   2. If `curl` is not installed in the VM (e.g. if you chose the Debian OS) then run: `sudo apt install curl`
   3. Run this to install IIAB: `curl d.iiab.io/install.txt | sudo bash`
   4. Follow the on-screen instructions carefully!  Read ["What services (IIAB apps) are suggested during installation?"](http://FAQ.IIAB.IO#What_services_.28IIAB_apps.29_are_suggested_during_installation.3F) if you want to know more about (1) MIN-sized, (2) MEDIUM-sized and (3) BIG-sized IIAB installs.
   6. It might take 10 minutes, or it might take 100 minutes, depending on CPU/bandwidth/disk and how you configured [/etc/iiab/local_vars.yml](http://FAQ.IIAB.IO#What_is_local_vars.yml_and_how_do_I_customize_it.3F)
   7. You might need to run `sudo iiab` several times, until it completes.
   8. When you eventually see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", photograph the instructions to obtain your [IIAB's IP Address](https://github.com/iiab/iiab-factory/blob/f37bfd994bd9b4cc2c12470736e7ee3cc6f41380/iiab#L502-L534) great tricks.  Raspberry Pi's official ["How to Find your IP Address"](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) instructions can also be extremely useful.
   9. Reboot the VM by running: `sudo reboot`
5. Browse to your VM's IP address (or try `http://box.lan`).  Explore and [install content](http://FAQ.IIAB.IO#How_do_I_customize_my_Internet-in-a-Box_home_page.3F) onto your IIAB!


### Ansible

Internet-in-a-Box uses [Ansible](http://wiki.laptop.org/go/IIAB/FAQ#What_is_Ansible_and_what_version_should_I_use.3F) (similar to Puppet, but acquired by Red Hat in October 2015) to install and configure all software packages.  Ansible uses [playbooks](https://docs.ansible.com/ansible/latest/user_guide/playbooks.html) as human-readable instruction files in [YAML](http://www.yaml.org/start.html) format.  Playbooks are divided into hosts, roles, and tasks.
```
├── roles
│   ├── 1-prep
│   │   ├─ defaults
|   |   |    ├──main.yml (variables defined at /opt/iiab/iiab/vars/default_vars.yml can be overridden by /etc/iiab/iiab/local_vars.yml)
│   │   ├── README.rst
│   │   ├── tasks
|   |   |    ├──main.yml (actions that install this role)
│   │   └── templates
|   |   |    ├──<text files where Ansible variables are substituted, using jinja2 templating e.g. {% <variable> %}>
│   ├── 2-common
│   │   ├── README.rst
│   │   ├── tasks
│   │   └── templates
```
Specifically, Ansible installs Internet-in-a-Box starting with 0-init, followed by Stages 1 to 9, and finally runs the network stage:
- [0-init](https://github.com/iiab/iiab/tree/master/roles/0-init)
- [1-prep](https://github.com/iiab/iiab/tree/master/roles/1-prep)
- [2-common](https://github.com/iiab/iiab/tree/master/roles/2-common)
- [3-base-server](https://github.com/iiab/iiab/tree/master/roles/3-base-server)
- [4-server-options](https://github.com/iiab/iiab/tree/master/roles/4-server-options)
- [5-xo-services](https://github.com/iiab/iiab/tree/master/roles/5-xo-services)
- [6-generic-apps](https://github.com/iiab/iiab/tree/master/roles/6-generic-apps)
- [7-edu-apps](https://github.com/iiab/iiab/tree/master/roles/7-edu-apps)
- [8-mgmt-tools](https://github.com/iiab/iiab/tree/master/roles/8-mgmt-tools)
- [9-local-addons](https://github.com/iiab/iiab/tree/master/roles/9-local-addons)
- [network](https://github.com/iiab/iiab/tree/master/roles/network)

Click on Stages 1 to 9 above for descriptions of their specific purposes.

At runtime (to build up your Internet-in-a-Box server) Ansible gathers system information making it available (as 'facts') and combines this with Ansible 'variables' to guide the installation process. The execution follows a sequence of cascading steps:

1. Bash script `./iiab-install` uses Ansible to run `/opt/iiab/iiab/iiab-stages.yml`

2. `iiab-stages.yml` calls 9+ aggregate roles (AKA stages, these are the numbered directories above, in /opt/iiab/iiab/roles) and then the network role.  It avoids repeating any of these 9 core install stages (in case of Internet glitches etc) by keeping a counter ("STAGE") in `/etc/iiab/iiab.env`  (Aside: the network role can also later be run using `./iiab-network`)

3. Each aggregate role AKA stage has a `<role>/tasks/main.yml` (formerly `<role>/meta/main.yml`) to invoke all needed roles and tasks.

Please refer to the [IIAB Architecture](https://github.com/iiab/iiab/wiki/IIAB-Architecture) and [IIAB Variables]( https://github.com/iiab/iiab/wiki/IIAB-Variables) pages for more detail.

Please also review "What is Ansible and what version should I use?" at http://FAQ.IIAB.IO

Take a look inside IIAB's script that installs the very latest Ansible release: https://github.com/iiab/iiab/blob/master/scripts/ansible

## Debugging

You can file bug reports on [GitHub](https://github.com/).

## Contributing

Contributions, issues, and feature requests are welcome!

Feel free to check the [issue page](https://github.com/iiab/iiab/issues). Please consider providing a descriptive title, your operating system information, error messages and steps to reproduce the issue.

* Read "[What are the best places for community support?](http://FAQ.IIAB.IO#What_are_the_best_places_for_community_support.3F)" and "[How can I help?](http://wiki.laptop.org/go/IIAB/FAQ#How_can_I_help.3F)" within our Frequently Asked Questions  ([FAQ.IIAB.IO](http://FAQ.IIAB.IO))

**_For more information on how to contribute, please see "[How can I help?](http://wiki.laptop.org/go/IIAB/FAQ#How_can_I_help.3F)" at http://FAQ.IIAB.IO and consider [contacting us](http://wiki.laptop.org/go/IIAB/FAQ#What_are_the_best_places_for_community_support.3F) directly, Thanks!_**

## Show your support

Give a ⭐️ if you like this project!

### Acknowledgements
