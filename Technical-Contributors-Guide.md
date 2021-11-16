### **_A small compassionate act enlarges the scope of community - Mary Anne Radmacher_**
<!--## **_Tolerance is the first principle of community; it is the spirit which conserves the best that all men think. - Helen Keller_**-->

# Technical Contributors Guide

This document is a step-by-step guide on how to install and operate Internet-in-a-Box (IIAB). The guide describes how to download packages, install software, and so on. We encourage all potential contributors to use the guide to try out IIAB!

Some parts of this document are taken from the previous ![IIAB Contributors Guide](https://github.com/iiab/iiab/wiki/IIAB-Contributors-Guide).

## Before You Begin

[Internet-in-a-Box (IIAB)](http://internet-in-a-box.org) runs on various GNU/Linux operating systems such as [Raspberry Pi OS, Ubuntu, Debian, Linux Mint](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems) &mdash; and possibly also other Linux distros if you [invest the effort](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems)!

You can install Internet-in-a-Box on x86_64 PCs/laptops and Raspberry Pi 3, 3 B+, 4 or 400.  Example PCs include Intel NUC and Gigabyte BRIX.  A VirtualBox VM can also be used for testing purposes.  Partial support is also available on OLPC laptops like the XO-1.5, XO-1.75, and XO-4.  Using Docker containers, however, is not recommended as our [Ansible](https://www.ansible.com/) provisioning system requires low-level access to the operating system.

Finally, running Internet-in-a-Box on the Raspberry Pi Zero W is also possible, if you transfer a working IIAB (microSD card) built in a Raspberry Pi 3, 3 B+, 4 or 400.

Please check out [FAQ.IIAB.IO](http://FAQ.IIAB.IO) and the HOW-TO videos on Internet-in-a-Box's [YouTube channel](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g).  You might also want to review Internet-in-a-Box's [upcoming milestones](https://github.com/iiab/iiab/milestones) on GitHub.

Before you install IIAB: please refer to the [hardware section of our FAQ](http://FAQ.IIAB.IO#What_hardware_should_I_use.3F) page for memory, storage, and network requirements for your platform.  Also, note that downloading content might take a long time on slower Internet connections.

Most all implementers should use IIAB's 1-line installer at: http://download.iiab.io

If you're a more advanced developer, you can also consider [building Internet-in-a-Box from scratch](https://github.com/iiab/iiab/wiki/IIAB-Installation#do-everything-from-scratch).

## :hammer: Requirements

* Terminal
* Text Editor (e.g. nano)
* Virtual Machine (e.g VirtualBox) or a PC or a recent $35+ Raspberry Pi

## :construction_worker: Getting Started

### Install IIAB on a Virtual Machine

1. Download and install [VirtualBox](https://www.virtualbox.org/wiki/Downloads).  Whether your host OS is Windows, Mac or Linux, the steps are nearly identical
2. Download and install a Virtual Machine (VM) that contains a [recent version of Ubuntu, Debian, or Mint)](https://github.com/iiab/iiab/wiki/IIAB-Platforms) from the [Linux Images website](https://www.linuxvmimages.com/).  Or, if you've created your own VM by freshly install an appropriate OS:
   - Use VirtualBox to set the VM's Network -> Adapter 1 -> Enabled Network Adapter -> **Attached to: Bridged Adapter**, so that other devices in your home/office will be able to browse this IIAB (as the final step below)
   - Use VirtualBox to set the VM's System -> Processor -> **Processor(s): 2** if you want your VM to reboot more reliably
3. Use VirtualBox to turn on (boot up) the VM
4. Open a Terminal in the running VM, to run all the commands below
   1. Make sure the VM in online.  To verify, run: `ping mit.edu`
   2. If `curl` is not installed in the VM (e.g. if you chose the Debian OS) then run: `sudo apt install curl`
   3. Run this to install IIAB: `curl d.iiab.io/install.txt | sudo bash`
   4. Choose what type of IIAB you want to install 1- Minimal, 2- Medium, 3- BIG. For more information see [What services (IIAB apps) are suggested during installation?](https://wiki.iiab.io/go/FAQ#What_services_.28IIAB_apps.29_are_suggested_during_installation.3F)
   5. Follow the on-screen instructions carefully!
   6. It might take 10 minutes, or it might take 100 minutes, depending on CPU/bandwidth/disk and how you configured [/etc/iiab/local_vars.yml](http://wiki.laptop.org/go/IIAB/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it.3F)
   6. You might need to run `sudo iiab` several times, until it completes
   7. When you eventually see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", read the instructions to obtain your IIAB's IP address.
   8. Reboot the VM by running: `sudo reboot`
5. Browse to your VM's IP address (or try `http://box.lan`).  Explore and [install content](http://FAQ.IIAB.IO#How_do_I_customize_my_Internet-in-a-Box_home_page.3F) onto your IIAB!

### Installing on Raspberry Pi

1. IF you don't know your ip address, feel free to consult [Raspberry Guide](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) or [Other useful guide](https://www.raspberrypistarterkits.com/how-to/find-raspberry-pi-ip-address/) 
2. To connect remotely, open a terminal and run `ssh pi@192.168.your.ip`
3. Verify if curl is installed by running that command in the terminal `sudo list "curl" `
4. If curl is already installed, proceed to the next step, otherwise run `sudo apt install curl` to install it
5. Open a Terminal and run that one line command `curl d.iiab.io/install.txt | sudo bash`
6. Choose what type of IIAB you want to install 1- Minimal, 2- Medium, 3- BIG. For more information see [What services (IIAB apps) are suggested during installation?](https://wiki.iiab.io/go/FAQ#What_services_.28IIAB_apps.29_are_suggested_during_installation.3F)
6. Follow the on-screen instructions carefully!
7. Once the installation is done run `sudo iiab` it will prompt you for a new password. You Might nned to run that command several times, until it completes
8. If you want to customize your IIAB you can run the following command `sudo nano /etc/iiab/local_vars.yml`
9. Once completely done open a web browser and type `localhost` to access your IIAB. Explore and [install content](http://FAQ.IIAB.IO#How_do_I_customize_my_Internet-in-a-Box_home_page.3F) onto your IIAB!



### Notes on Ansible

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

You can file bug reports on [GitHub](https://github.com/)

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

Feel free to check the [issue page](https://github.com/iiab/iiab/issues). Please consider providing a descriptive title, your operating system information, error messages and steps to reproduce the issue.

* Read "[What are the best places for community support?](http://FAQ.IIAB.IO#What_are_the_best_places_for_community_support.3F)" and "[How can I help?](http://wiki.laptop.org/go/IIAB/FAQ#How_can_I_help.3F)" within our Frequently Asked Questions  ([FAQ.IIAB.IO](http://FAQ.IIAB.IO))

**_For more information on how to contribute, please see "[How can I help?](http://wiki.laptop.org/go/IIAB/FAQ#How_can_I_help.3F)" at http://FAQ.IIAB.IO and consider [contacting us](http://wiki.laptop.org/go/IIAB/FAQ#What_are_the_best_places_for_community_support.3F) directly, Thanks!_**

## Show your support

Give a ⭐️ if you like this project!


### Acknowledgements