## **_Tolerance is the first principle of community; it is the spirit which conserves the best that all men think. - Helen Keller_**

# Docs Technical Contributor Guide

This document is a step-by-step guide on how to install and operate Internet in a Box locally, which involves downloading packages, installing software, and so on. We encourage all potential contributors to try to work locally, following this guide.

Some parts of this document are taken from the previous IIAB Contributors Guide. Feel free to consult it at [IIAB Contributors Guide](https://github.com/iiab/iiab/wiki/IIAB-Contributors-Guide)

## Before you begin

[Internet-in-a-Box (IIAB)](http://internet-in-a-box.org) runs on various GNU/Linux operating systems such as [Raspberry Pi OS, Ubuntu, Debian, Linux Mint](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems) &mdash; and possibly also on CentOS, Fedora, Ubermix and DietPi if you [invest the effort](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems)!

You can install Internet-in-a-Box on x86_64 PCs/laptops and Raspberry Pi 3, 3 B+, 4 or 400.  Example PCs include Intel NUC and Gigabyte BRIX.  A VirtualBox VM can also be used for testing purposes.  Partial support is also available on OLPC laptops like the XO-1.5, XO-1.75, and XO-4.  Using Docker containers, however, is not recommended as our [Ansible](https://www.ansible.com/) provisioning system requires low-level access to the operating system.

Finally, running Internet-in-a-Box on the Raspberry Pi Zero W is also possible, if you transfer a working IIAB (microSD card) built in a Raspberry Pi 3, 3 B+ or 4.

Please see ["What hardware should I use?"](http://wiki.laptop.org/go/IIAB/FAQ#What_hardware_should_I_use.3F) at [FAQ.IIAB.IO](http://FAQ.IIAB.IO) and the HOW-TO videos on Internet-in-a-Box's [YouTube channel](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g).  You might also want to review Internet-in-a-Box's [upcoming milestones](https://github.com/iiab/iiab/milestones) on GitHub.

Before you install IIAB, please refer to the [hardware section of our FAQ](http://FAQ.IIAB.IO#What_hardware_should_I_use.3F) page for memory, storage, and network requirements for your platform.  Also, note that downloading content might take a long time on slower Internet connections.

Most all implementers should use IIAB's 1-line installer at http://download.iiab.io <!--where you can click on the version number, e.g. [7.0](http://download.iiab.io/7.0/).-->

If you are a developer, consider [building Internet-in-a-Box from scratch](https://github.com/iiab/iiab/wiki/IIAB-Installation#do-everything-from-scratch).

_For more info, see also the HOW-TO videos on Internet-in-a-Box's [YouTube channel](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g) (several available as [.mp4 and .webm](http://d.iiab.io/content/videos))._

##  :hammer: Requirements

* Git
* Virtual Machine (VirtualBox or VMware) preferably VirtualBox
* Terminal
* Code Editor (optional)

## :construction_worker: Getting Started

### Installing on Virtual Machine 

Whether on Windows or Mac the steps are identicals, you will only need to download the correct version according to your operating system.

1. Download and install Git [git-smc.com](https://git-scm.com/downloads)
2. Download and install VirtualBox [VirtualBox Official Website](https://www.virtualbox.org/wiki/Downloads)
3. Download and install VirtualBox Extension Pack [VirtualBox Official Website](https://www.virtualbox.org/wiki/Downloads)
4. Download and install one of the Linux distributions of your choice preferably the latest stable release (Ubuntu, Debian, Mint) [Linux Virtual Images Website](https://www.linuxvmimages.com/)
5. Open a terminal and run that one line command `curl d.iiab.io/install.txt | sudo bash`. If for some reason curl is not installed in your distro, please run `sudo apt install curl` after the installation re-run the previous command. 
6. Once the installation is done run `sudo iiab` it will prompt you for a new password. 
7. If you want to customize your IIAB you can run the following commande `sudo nano /etc/iiab/local_vars.yml`
8. Once completely done open a web browser and type `localhost` to access your IIAB

### Installing on Raspberry Pi

1. Open a terminal  and run `ssh pi@192.x.x.x`
2. Enter the default password  `raspberry`
3. change the password with the `passwd` command for more security 
4. Open a terminal and run that one line command `curl d.iiab.io/install.txt | sudo bash`. If for some reason curl is not installed in your distro, please run `sudo apt install curl` after the installation re-run the previous command. 
5. Once the installation is done run `sudo iiab` it will prompt you for a new password. 
6. If you want to customize your IIAB you can run the following commande `sudo nano /etc/iiab/local_vars.yml`
7. Once completely done open a web browser and type `localhost` to access your IIAB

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