### **_A small compassionate act enlarges the scope of community ~ Mary Anne Radmacher_**
<!--## **_Tolerance is the first principle of community; it is the spirit which conserves the best that all men think. - Helen Keller_**-->

# Technical Contributors Guide

This document is a step-by-step guide on how to install and get to know [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org) software.  <!--The guide describes how to download packages, install software, and so on.-->  We encourage all potential contributors to use this guide to try out IIAB!


# Table of Contents 
1. [Before You Begin](#technical-contributors-guide)
2. [Requirements](#hammer-requirements)
3. [Getting Started Examples](#construction_worker-getting-started-examples)
   1. [Install IIAB on Raspberry Pi](#install-iiab-on-raspberry-pi)
   2. [Install IIAB on Linux Mint](#install-iiab-on-linux-mint)
   3. [Install IIAB on a Virtual Machine](#install-iiab-on-a-virtual-machine)
4. [Understanding Ansible](#understanding-ansible)
5. [Low-Bandwidth Screen Sharing](#low-bandwidth-screen-sharing)
6. [Debugging](#debugging)
7. [Contributing](#contributing)
8. [Show Your Support](#show-your-support)
9. [Acknowledgements](#acknowledgements)

## Before You Begin

[Internet-in-a-Box (IIAB)](http://internet-in-a-box.org) runs on various GNU/Linux operating systems such as [Raspberry Pi OS, Ubuntu, Debian, Linux Mint](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems) &mdash; and possibly also other Linux distros if you [invest the effort](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems)!

You can install IIAB on x86_64 PCs/laptops and Raspberry Pi 3, 3 B+, 4 or 400.  Or you can use a VirtualBox VM (Virtual Machine), e.g. for testing purposes.  Using Docker containers however, is not recommended, as our [Ansible](#understanding-ansible) provisioning requires low-level access to the operating system.

Finally, running IIAB on the [$10 Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/) or the [$15 Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) is also possible, if you transfer a working IIAB (microSD card) built in a Raspberry Pi 3, 3 B+, 4 or 400.

Please check out [FAQ.IIAB.IO](http://FAQ.IIAB.IO) and the HOW-TO videos on Internet-in-a-Box's [YouTube channel](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g).  You might also want to review Internet-in-a-Box's [upcoming milestones](https://github.com/iiab/iiab/milestones) on GitHub.

Before you install IIAB: please refer to the [hardware section of our FAQ](http://FAQ.IIAB.IO#What_hardware_should_I_use.3F) page for memory, storage, and network requirements for your platform.  Also, note that downloading content might take a long time on slower Internet connections.

To begin, most all implementers should use IIAB's 1-line installer at: http://download.iiab.io

If you're a more advanced developer, you can also consider [building Internet-in-a-Box from scratch](https://github.com/iiab/iiab/wiki/IIAB-Installation#do-everything-from-scratch).

## :hammer: Requirements

* Hardware: A recent $35+ Raspberry Pi, or a fresh x86-64 laptop/PC/Mac (Intel chip)/Virtual Machine (VM)
* OS: A recent version of Ubuntu, Debian, Linux Mint or Raspberry Pi OS
* A Text Editor like [nano](https://www.nano-editor.org/)
<!--* Linux Terminal-->

## :construction_worker: Getting Started Examples

To help new contributors understand how to get started with IIAB, we provide three example install paths to choose from in this guide. More advanced implementers can look over [other possible platforms](https://github.com/iiab/iiab/wiki/IIAB-Platforms).

### Install IIAB on Raspberry Pi

1. Install [Raspberry Pi OS](https://www.raspberrypi.com/software/) onto a microSD card using the [most recent 32-bit image](https://www.raspberrypi.com/software/operating-systems/).
2. Insert the microSD card into the Raspberry Pi and turn it on.
3. Connect your Raspberry Pi to the Internet, using Ethernet or WiFi.
4. Figure out your Raspberry Pi's IP Address (e.g. on your home's network).  Typically this is 192.168.0.x &mdash; use Raspberry Pi's official ["How to Find your IP Address"](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) instructions or these [additional tips](https://www.raspberrypistarterkits.com/how-to/find-raspberry-pi-ip-address/).
5. Open a Terminal on the Raspberry Pi, using an attached screen or a remote connection (e.g. `ssh pi@192.168.0.x`).  Then run these commands:
   1. Make sure you're online.  To verify, run: `ping mit.edu`
   2. Run this to install IIAB: `curl d.iiab.io/install.txt | sudo bash`
   3. Follow the on-screen instructions carefully!  Read ["What services (IIAB apps) are suggested during installation?"](http://FAQ.IIAB.IO#What_services_.28IIAB_apps.29_are_suggested_during_installation.3F) if you want to know more about (1) MIN-sized, (2) MEDIUM-sized and (3) BIG-sized IIAB installs.
   4. You might need to run `sudo iiab` several times, until it completes.  It might take 15 minutes, or it might take an hour or more, depending on CPU/bandwidth/disk and how you configured [/etc/iiab/local_vars.yml](http://FAQ.IIAB.IO#What_is_local_vars.yml_and_how_do_I_customize_it.3F)
   5. Finally, when you see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", photograph the [instructions](https://github.com/iiab/iiab-factory/blob/f37bfd994bd9b4cc2c12470736e7ee3cc6f41380/iiab#L502-L534).
   6. Reboot by running: `sudo reboot`
6. Browse to your IIAB's above-mentioned IP address (or try `http://box.lan`).  Explore and [install content](http://FAQ.IIAB.IO#How_do_I_customize_my_Internet-in-a-Box_home_page.3F) onto your IIAB!

### Install IIAB on Linux Mint
<!--(or another Linux OS with a graphical desktop)-->

1. Install a fresh copy of the latest [Linux Mint](https://linuxmint.com/) OS onto your PC.
2. Open a Terminal on this PC, to run these commands:
   1. Make sure you're online.  To verify, run: `ping mit.edu`
   2. Run this to install IIAB: `curl d.iiab.io/install.txt | sudo bash`
   3. Follow the on-screen instructions carefully!  Read ["What services (IIAB apps) are suggested during installation?"](http://FAQ.IIAB.IO#What_services_.28IIAB_apps.29_are_suggested_during_installation.3F) if you want to know more about (1) MIN-sized, (2) MEDIUM-sized and (3) BIG-sized IIAB installs.
   4. You might need to run `sudo iiab` several times, until it completes.  It might take 15 minutes, or it might take an hour or more, depending on CPU/bandwidth/disk and how you configured [/etc/iiab/local_vars.yml](http://FAQ.IIAB.IO#What_is_local_vars.yml_and_how_do_I_customize_it.3F)
   5. Finally, when you see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", photograph the instructions to obtain your [IIAB's IP Address](https://github.com/iiab/iiab-factory/blob/f37bfd994bd9b4cc2c12470736e7ee3cc6f41380/iiab#L502-L534).  See also: [How to Find your IP Address](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address)
   6. Reboot by running: `sudo reboot`
3. Browse to your IIAB's above-mentioned IP address (or try `http://box.lan`).  Explore and [install content](http://FAQ.IIAB.IO#How_do_I_customize_my_Internet-in-a-Box_home_page.3F) onto your IIAB!

### Install IIAB on a Virtual Machine

1. Download and install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) onto Windows, Mac or Linux. 
   - **M1 Mac Warning**: As of November 2021, VirtualBox does not run on M1 Macs. Additionally, content such as Wikipedia (all ZIM files) does not work on M1 Macs, no matter what virtualization product you use (Parallels, UTM or Multipass). See [#3039](https://github.com/iiab/iiab/issues/3039) for more details.
2. Download and install a Virtual Machine (VM) that contains a [recent version of Ubuntu, Debian, or Mint)](https://github.com/iiab/iiab/wiki/IIAB-Platforms) from the [Linux Images website](https://www.linuxvmimages.com/).  Or, if you have created your own VM by freshly installing an appropriate OS:
   - Use VirtualBox to set the VM's Network -> Adapter 1 -> Enabled Network Adapter -> **Attached to: Bridged Adapter**, so that other devices in your home/office will be able to browse this IIAB (as the final step below).
   - Use VirtualBox to set the VM's System -> Processor -> **Processor(s): 2** if you want your VM to reboot more reliably.
   - Mac: You may have to open System Preferences -> Security & Privacy -> click on the padlock to allow VirtualBox to be installed. Follow the on screen instructions to update the app privileges while installing.
3. Use VirtualBox to turn on (boot up) the VM.
4. Open a Terminal in the running VM, to run these commands:
   1. Make sure you're online.  To verify, run: `ping mit.edu`
   2. Run this to install IIAB: `curl d.iiab.io/install.txt | sudo bash`
   3. Follow the on-screen instructions carefully!  Read ["What services (IIAB apps) are suggested during installation?"](http://FAQ.IIAB.IO#What_services_.28IIAB_apps.29_are_suggested_during_installation.3F) if you want to know more about (1) MIN-sized, (2) MEDIUM-sized and (3) BIG-sized IIAB installs.
   4. You might need to run `sudo iiab` several times, until it completes.  It might take 15 minutes, or it might take an hour or more, depending on CPU/bandwidth/disk and how you configured [/etc/iiab/local_vars.yml](http://FAQ.IIAB.IO#What_is_local_vars.yml_and_how_do_I_customize_it.3F)
   5. Finally, when you see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", photograph the instructions to obtain your [IIAB's IP Address](https://github.com/iiab/iiab-factory/blob/f37bfd994bd9b4cc2c12470736e7ee3cc6f41380/iiab#L502-L534).  See also: [How to Find your IP Address](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address)
   6. Reboot by running: `sudo reboot`
5. Browse to your IIAB's above-mentioned IP address (or try `http://box.lan`).  Explore and [install content](http://FAQ.IIAB.IO#How_do_I_customize_my_Internet-in-a-Box_home_page.3F) onto your IIAB!

## Understanding Ansible

Internet-in-a-Box uses [Ansible](http://wiki.laptop.org/go/IIAB/FAQ#What_is_Ansible_and_what_version_should_I_use.3F) (similar to Puppet, but acquired by Red Hat in October 2015) to install and configure all software packages.  Ansible uses [playbooks](https://docs.ansible.com/ansible/latest/user_guide/playbooks.html) as human-readable instruction files in [YAML](https://yaml.org/) format.  Playbooks are divided into hosts, roles, and tasks.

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

## Low-Bandwidth Screen Sharing

Live collaboration over low-bandwidth connections is possible!

Everyone will be able to type simultaneously in the same [Linux Terminal (command-line interface)](https://www.linuxjournal.com/content/linux-command-line-interface-introduction-guide).

Instructions:

1. Invite people to [ssh](https://www.baeldung.com/cs/ssh-intro) to your Internet-in-a-Box (IIAB).
   1. To simplify, ask each person to log into the same account, e.g. username [iiab-admin](https://github.com/iiab/iiab/tree/master/roles/iiab-admin#iiab-admin-readme).
   2. You can remind everyone who's already logged into your IIAB, by running: `sudo wall "Hi everyone! Remember to log in as username iiab-admin"`
2. The [screen command](https://linuxize.com/post/how-to-use-linux-screen/) should already be installed.  But if not, run: `sudo apt install screen`
3. Run `screen -ls` to see if somebody else has already started a screen session:
   - If you DO see "There is a screen on:" then run `screen -x` to join a pre-existing screen session.
   - If you DON'T see "There is a screen on:" then you are the 1st person to arrive — so run `screen` to start a screen session for everyone.
4. _Everybody who's connected can now type and run commands together!_
5. Type **Ctrl-a ?** for help.
6. If you want to end the screen sharing session for everyone, run: `exit`

## Debugging

Please file bug reports on GitHub at: https://github.com/iiab/iiab/issues (Click "New Issue" to create an issue).

## Contributing

Contributions, issues, and feature requests are welcome!

Feel free to check the [issue page](https://github.com/iiab/iiab/issues). Please consider providing a descriptive title, your operating system information, error messages and steps to reproduce the issue.

* Read "[What are the best places for community support?](http://FAQ.IIAB.IO#What_are_the_best_places_for_community_support.3F)" and "[How can I help?](http://wiki.laptop.org/go/IIAB/FAQ#How_can_I_help.3F)" within our Frequently Asked Questions  ([FAQ.IIAB.IO](http://FAQ.IIAB.IO))

**_For more information on how to contribute, please see "[How can I help?](http://wiki.laptop.org/go/IIAB/FAQ#How_can_I_help.3F)" at http://FAQ.IIAB.IO and consider [contacting us](http://wiki.laptop.org/go/IIAB/FAQ#What_are_the_best_places_for_community_support.3F) directly, Thanks!_**

## Show Your Support

Give a ⭐️ if you like this project!

## Acknowledgements

Some parts of this document are taken from the previous [IIAB Contributors Guide](https://github.com/iiab/iiab/wiki/IIAB-Contributors-Guide).
