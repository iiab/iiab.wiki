<!--# Technical Contributors Guide-->

This document is a step-by-step guide on how to install and get to know [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org) software.  <!--The guide describes how to download packages, install software, and so on.-->  We encourage all potential contributors to use this guide to try out IIAB!

<img src="https://download.iiab.io/content/axim-ghana-2015m.jpg">

### **_A small compassionate act enlarges the scope of community ~ Mary Anne Radmacher_**
<!--## **_Tolerance is the first principle of community; it is the spirit which conserves the best that all men think. - Helen Keller_**-->

# :bookmark_tabs: Table of Contents

1. [Before You Begin](#goggles-before-you-begin)
2. [Requirements](#hammer-requirements)
3. [Getting Started Examples](#construction_worker-getting-started-examples)
   1. [Install IIAB on Raspberry Pi](#install-iiab-on-raspberry-pi)
   2. [Install IIAB on an old laptop/PC](#install-iiab-on-an-old-laptoppc)
   3. [Install IIAB on a Virtual Machine](#install-iiab-on-a-virtual-machine)
4. [Understanding Ansible](#female_detective-understanding-ansible)
5. [Low-Bandwidth Screen Sharing](#technologist-low-bandwidth-screen-sharing)
6. [Report a Bug](#bowtie-report-a-bug)
7. [Contributing](#mechanic-contributing)
8. [Show Your Support](#open_hands-show-your-support)
9. [Acknowledgements](#acknowledgements)

## :goggles: Before You Begin

IIAB ([video introduction](https://youtu.be/S79H7vYRMuM)) runs on various GNU/Linux operating systems such as Raspberry Pi OS, Ubuntu, Debian and Linux Mint &mdash; and possibly also other Linux distros if you [invest the effort!](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems)

You can install IIAB on Raspberry Pi 3, 3 B+, 4, 400, 5, 500, 500+ or an x86_64 laptop/PC.  Running IIAB on <!-- the [$10 Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/) or --> the [$15 Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) is also possible, if you prepare the IIAB microSD card in a more powerful Raspberry Pi, then move it to the Zero 2 W.

On PC-like hardware, refer to the [hardware section of our FAQ](https://wiki.iiab.io/go/FAQ#What_hardware_should_I_use%3F) for memory, storage, and network requirements.  Also consider installing IIAB on a VM (Virtual Machine), e.g. for testing purposes.

Please avoid Docker, as our [Ansible](#female_detective-understanding-ansible) provisioning requires low-level access to the operating system.

In all cases, check out [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ) and the HOW-TO videos on Internet-in-a-Box's [YouTube channel](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g).  Also see our [upcoming milestones](https://github.com/iiab/iiab/milestones) on GitHub.

_To begin, most people should use IIAB's 1-line installer to get the very latest: https://download.iiab.io_

Or if you're in a hurry and have a Raspberry Pi, [write a ready-made IIAB image](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Summary#iiab-images-for-raspberry-pi) to a microSD card, then insert it into almost any recent Raspberry Pi.  New images are built regularly, and include the latest IIAB software.

Conversely if you're a traditionalist, you can install IIAB [step-by-step from scratch](https://github.com/iiab/iiab/wiki/IIAB-Installation#do-everything-from-scratch).

_Regardless:_ after IIAB software is installed, please be patient when downloading content over a slow Internet connection, which can sometimes take many hours indeed!

## :hammer: Requirements

* Hardware: A $35+ Raspberry Pi, an x86_64 laptop/PC, or a VM (virtual machine)
* OS: A [very recent](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems) version of [Raspberry Pi OS, Ubuntu, Debian or Linux Mint](https://wiki.iiab.io/go/FAQ#What_OS_should_I_use%3F)
* A [basic understanding of Linux](https://www.linuxjournal.com/content/linux-command-line-interface-introduction-guide) <!-- https://www.linkedin.com/pulse/essential-linux-commands-every-engineer-should-know-bhandari-ph-d--hwfac --> will help!  ([1 hour free lesson](https://ubuntu.com/tutorials/command-line-for-beginners))
<!--* A Text Editor like [nano](https://www.nano-editor.org/docs.php)-->
<!--* Linux Terminal-->

## :construction_worker: Getting Started Examples

To help new contributors get started with IIAB, we provide 3 example install paths below.

(If necessary, [other platforms](https://github.com/iiab/iiab/wiki/IIAB-Platforms) are also possible.)

### Install IIAB on Raspberry Pi

<!--      - Manual steps that are NO LONGER NECESSARY:
        - Instead of (1) above: If your Raspberry Pi is ["headless"](https://www.raspberrypi.com/documentation/computers/configuration.html#setting-up-a-headless-raspberry-pi) (i.e. doesn't have an attached screen) pre-enable SSH by placing a [file named `ssh` without any extension](https://www.raspberrypi.com/documentation/computers/remote-access.html#enabling-the-server) onto the boot partition of the microSD card.
        - Instead of (2) above: If your Raspberry Pi is "headless", you also need to [set up its username and password in advance](https://www.raspberrypi.com/documentation/computers/configuration.html#configuring-a-user), within `userconf.txt` on the boot partition of the microSD card.
        - Instead of (3) above: If necessary, you can set up [wpa_supplicant.conf for headless Wi-Fi](https://www.raspberrypi.com/documentation/computers/configuration.html#configuring-networking-2) in advance. -->

1. Install [64-bit Raspberry Pi OS](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-64-bit) onto a microSD card: <!-- using the [most recent 64-bit image](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-64-bit): -->
   1. **_IF YOU HAVE A PC, LAPTOP OR MAC:_**
      - Your PC, laptop or Mac must have a built-in slot for SD cards — or an external [USB card reader](https://www.amazon.com/Best-Sellers-Computer-Memory-Card-Readers/zgbs/pc/516872) (typically $10).
      - Insert a blank/new microSD card.
      - Install [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (please use version [2.1.0+](https://github.com/raspberrypi/rpi-imager/releases)) onto your computer, then run the program.
      - Raspberry Pi Imager guides you through these 5 tabs ([full instructions](https://www.raspberrypi.com/documentation/computers/imager.html#write-an-image)).  Click **NEXT** after each choice:
        1. **Device:** Select the Raspberry Pi you're going to use.
        2. **OS:** Choose any version of _64-bit Raspberry Pi OS_.
        3. **Storage:** Select your microSD card.  EVERYTHING ON IT WILL BE ERASED, so check that it's the right one!
        4. **Customisation:** Set up your Raspberry Pi in advance ([details](https://www.raspberrypi.com/documentation/computers/imager.html#os-customisation)).  In particular:
           - **Localisation:** Choose your capital city, time zone and keyboard layout.
           - **User:** Set a username and password.
           - **Wi-Fi:** Leave this blank if you can use an Ethernet cable, even if Imager suggests your own Wi-Fi network.  ONLY IF AN ETHERNET CABLE (to the Internet) IS ABSOLUTELY NOT AVAILABLE, enter a valid Wi-Fi SSID and password.
           - **Remote access:** Turn on **Enable SSH** ([what is SSH?](https://www.baeldung.com/cs/ssh-intro)) and choose **Use password authentication**.
        5. **Writing:** Review your choices, click **WRITE**, and confirm!  Writing the OS to your microSD card will take a few minutes.
   2. **_OR USE A RASPBERRY PI 4, 400, 5, 500 OR 500+ BY ITSELF:_** &nbsp;(Raspberry Pi 3 and Zero 2 W can't do this)
      - Your Raspberry Pi MUST have a keyboard, a screen AND an Ethernet cable connected to live Internet.  A mouse is recommended.
      - Insert a blank/new microSD card into your Raspberry Pi.
      - [Hold down the *SHIFT* key](https://www.raspberrypi.com/documentation/computers/imager.html#network-install) as you turn it on.  Within about 4 minutes, Raspberry Pi Imager should appear on screen.
        - If it doesn't, [update](https://www.raspberrypi.com/documentation/computers/configuration.html#update-bootloader-version) your Raspberry Pi's bootloader (especially if it's older than 2024!) and try again.
      - Follow the same 5 tabs as above: **Device**, **OS**, **Storage**, **Customisation** (leave Wi-Fi blank) and **Writing**.
      - When the **Done** tab appears, click **REBOOT** to launch the OS, and skip ahead to Step 4.
2. Insert the microSD card into the Raspberry Pi and turn it on.
3. Connect your Raspberry Pi to the Internet — using an Ethernet cable if possible — so the Raspberry Pi's internal IIAB hotspot can be created without confusion!
   - If Ethernet is impossible in your situation, use Wi-Fi instead (to connect your Raspberry Pi to the Internet).
   - If your Raspberry Pi is "headless", figure out its IP Address (e.g. on your home's network) so you can ssh into it.  Typically this is 192.168.0.x &mdash; use Raspberry Pi's official ["Find the IP address of your [IIAB] Raspberry Pi"](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) instructions.  (Ubuntu's own instructions for [determining the Pi’s IP address](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#4-boot-ubuntu-server) are also useful.)
4. Open a Terminal on the Raspberry Pi, using an attached screen or a remote connection (e.g. `ssh username@192.168.0.x`), to run these commands:
   1. Make sure you're online.  To verify, run: `ping -c 4 mit.edu`
   2. Run this to install IIAB: `curl iiab.io/install.txt | bash` &nbsp;(if `curl` is not found, first run: `sudo apt install curl`)
   3. Follow the on-screen instructions carefully!  Read ["What services (IIAB apps) are suggested during installation?"](https://wiki.iiab.io/go/FAQ#What_services_%28IIAB_apps%29_are_suggested_during_installation%3F) if you want to know more about (1) SMALL, (2) MEDIUM and (3) LARGE-sized IIAB installs.
   4. The Raspberry Pi might reboot in the first few minutes, after applying system/security updates.
   5. Run `sudo iiab` as many times as necessary, until it completes.  It might take 15 minutes, or it might take an hour or more — depending on CPU/bandwidth/disk/temperature and how you configured [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
   6. Finally, when you see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", take a photo of the on-screen [instructions](https://github.com/iiab/iiab-factory/blob/01765621774c37fc73c5ef96c226a375cd078db7/iiab#L582-L609).  See also: [Find the IP address of your [IIAB] Raspberry Pi](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address)
   7. Press Enter to reboot your IIAB (Raspberry Pi).
5. After a couple minutes, connect any laptop or phone to Wi-Fi hotspot "Internet in a Box" and browse to `http://box.lan`.  Or from your usual network, browse to `http://box.local` or your IIAB's IP address (from the photo you took).  Then explore and [install content](https://wiki.iiab.io/go/FAQ#How_do_I_customize_my_Internet-in-a-Box_home_page%3F) onto your IIAB!

### Install IIAB on an old laptop/PC
<!--(or another Linux OS with a graphical desktop)-->

1. Almost any laptop or PC from the past decade should work, if its CPU is x86_64 (also known as amd64).
2. Install the latest [Ubuntu Desktop](https://ubuntu.com/tutorials/install-ubuntu-desktop), [Ubuntu Server](https://ubuntu.com/tutorials/install-ubuntu-server), [Linux Mint](https://linuxmint.com/download.php), or [Debian (amd64)](https://www.debian.org/download) <!-- https://www.debian.org/distrib/netinst --> onto the laptop/PC.
3. Open a Terminal on the laptop/PC, to run these commands:
   1. Make sure you're online.  To verify, run: `ping -c 4 mit.edu`
   2. Run this to install IIAB: `curl iiab.io/install.txt | bash` &nbsp;(if `curl` is not found, first run: `sudo apt install curl`)
   3. Follow the on-screen instructions carefully!  Read ["What services (IIAB apps) are suggested during installation?"](https://wiki.iiab.io/go/FAQ#What_services_%28IIAB_apps%29_are_suggested_during_installation%3F) if you want to know more about (1) SMALL, (2) MEDIUM and (3) LARGE-sized IIAB installs.
   4. Your laptop/PC might reboot in the first few minutes, after applying system/security updates.
   5. Run `sudo iiab` as many times as necessary, until it completes.  It might take 15 minutes, or it might take an hour or more — depending on CPU/bandwidth/disk and how you configured [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
   6. Finally, when you see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", take a photo of the on-screen [instructions](https://github.com/iiab/iiab-factory/blob/01765621774c37fc73c5ef96c226a375cd078db7/iiab#L582-L609).  See also: [Find the IP address of your [IIAB] Raspberry Pi](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) (these tips also help if your IIAB is not a Raspberry Pi!)
   7. Press Enter to reboot your IIAB (laptop/PC).
4. After a couple minutes, browse to `http://localhost` on the laptop/PC itself.  Or from another device on the same network, browse to `http://box.local` or your IIAB's IP address (from the photo you took).  Then explore and [install content](https://wiki.iiab.io/go/FAQ#How_do_I_customize_my_Internet-in-a-Box_home_page%3F) onto your IIAB!

### Install IIAB on a Virtual Machine

1. Choose 1 of these 2 ways to create a VM (virtual machine).  Both work well on Linux, Windows 11 Pro and Macs.  (On Windows Home, use VirtualBox.)
   - **[Install Multipass](https://canonical.com/multipass/install) to get moving quickly.**
     - **Then create an Ubuntu 26.04 VM as follows:**
       * ON LINUX: Set up a basic VM, by running `multipass launch -n box -c 2 -m 2G -d 25G` _**OR**_ if you want your VM to also get an IP Address like 192.168.0.x from your home router, <!-- be cautious with [canonical/multipass#2537](https://github.com/canonical/multipass/issues/2537#issuecomment-1112142981) and run these 2 commands run as root BEFORE you create/launch the VM: `snap install lxd` then `multipass set local.driver=lxd`.  If so, --> run `multipass networks` to find the name of your PC's network interface (this example uses `enp1s0`, but yours may differ), learn about how to [add this network interface](https://canonical.com/multipass/docs/latest/how-to-guides/manage-instances/set-up-custom-networking/#bridging) [to the VM](https://canonical.com/multipass/docs/latest/how-to-guides/manage-instances/add-a-network-to-an-existing-instance/), and finally create the VM by running: `multipass launch -n box -c 2 -m 2G -d 25G --network enp1s0`
       * ON WINDOWS 11 PRO: Set up a basic VM, by running `multipass launch -n box -c 2 -m 2G -d 25G`.  (Getting your VM to also have an IP Address like 192.168.0.x from your home router is tricky on Windows.  If you want to try, run `multipass networks` and proceed much as above.)  <!-- and read [canonical/multipass#2500](https://github.com/canonical/multipass/issues/2500#issuecomment-1083206182). -->  IN ALL CASES: Keep the VM named `box` on Windows, to simplify your life!  Why?  As of 2026, Multipass still [requires](https://github.com/iiab/calibre-web/wiki#wrench-installation) that `/etc/hostname` (within any VM on Windows) always match the original name of the VM ([#255](https://github.com/canonical/multipass/issues/255), [#3346](https://github.com/canonical/multipass/issues/3346)), otherwise the VM can never be rebooted!
       * ON MAC: Run `multipass networks` to find the name of your Mac's network interface (typically `en0`) then create the VM by running `multipass launch -n box -c 2 -m 2G -d 25G --network en0` (your VM should also get an IP Address like 192.168.0.x from your home router).
     * Run `multipass shell box` to shell into the VM you just created.
     * _Then jump to Step 2 below!_
   - **Or install [VirtualBox](https://www.virtualbox.org/wiki/Downloads), if you prefer that over Multipass:**  <!-- &mdash; as of August 2024, this required a [VirtualBox test build](https://apple.stackexchange.com/questions/422565/does-virtualbox-run-on-apple-silicon/463521#463521) on new M1/M2/M3/M4 Macs:** -->  <!-- and Alternative Option:** --><!-- * Prior to October 2022, VirtualBox did not run on Macs with M1 or M2 chips.  As of 2023, the VirtualBox M1/M2 warning (above) still applies (but can possibly be ignored?!) --> <!--     * CAUTION: Content such as Wikipedia (all ZIM files) does not yet work on M1/M2/M3/M4 Macs, no matter what virtualization product you use (Multipass, Parallels, VirtualBox, VMWare or UTM).  See [#3039](https://github.com/iiab/iiab/issues/3039) for more details. --> <!--     * _Finally if you also have a Raspberry Pi,_ one alternative (bypassing all other steps below) is to very directly install a [pre-built IIAB image](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Summary#iiab-images-for-raspberry-pi) onto any microSD card (instead of a VM, done!) --> <!--     * CAUTION: The catch (similar to above!) is that [Raspberry Pi Imager](https://www.raspberrypi.com/software/) may not run well on M1/M2 Macs.  See [raspberrypi/rpi-imager#235](https://github.com/raspberrypi/rpi-imager/issues/235) for details, e.g. if necessary Macs with M1/M2 chips can run the [Rosetta 2](https://en.wikipedia.org/wiki/Rosetta_(software)#Rosetta_2) emulator.  (If so you can install this by running `softwareupdate --install-rosetta` at the macOS Terminal command-line, and then try running Raspberry Pi Imager via emulation.) --> <!--     * Then [run Raspberry Pi Imager](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Installation#macos), as outlined in [IIAB Docs](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Summary#iiab-images-for-raspberry-pi).  See [raspberrypi/rpi-imager#235](https://github.com/raspberrypi/rpi-imager/issues/235) for more details. -->
     * Download a ready-made VM that contains a [very recent version of Ubuntu or Debian](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems), e.g. Ubuntu 26.04 or Debian 13 from the [Linux VM Images website](https://www.linuxvmimages.com/).  Or create your own VM, by freshly installing a [supported OS](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems).  Either way:
       - Use VirtualBox to set the VM's Network > Adapter 1 > Enable Network Adapter > **Attached to: Bridged Adapter**, so that other devices in your home/office will be able to browse this IIAB (as the final step below).
       - Use VirtualBox to set the VM's System > Processor > **Processor(s): 2** if you want your VM to reboot more reliably.
       - On Mac: You may have to open System Settings > Privacy & Security, to allow VirtualBox to be installed.  Also, Macs with Apple silicon (M1 or newer) need an ARM64 version of the OS, not x86_64/amd64.
     * Use VirtualBox to turn on (boot up) the VM.
2. At the command-line in the running VM (open a Terminal if necessary!) run these commands:
   1. Make sure you're online.  To verify, run: `ping -c 4 mit.edu`
   2. Run this to install IIAB: `curl iiab.io/install.txt | bash` &nbsp;(if `curl` is not found, first run: `sudo apt install curl`)
   3. Follow the on-screen instructions carefully!  Read ["What services (IIAB apps) are suggested during installation?"](https://wiki.iiab.io/go/FAQ#What_services_%28IIAB_apps%29_are_suggested_during_installation%3F) if you want to know more about (1) SMALL, (2) MEDIUM and (3) LARGE-sized IIAB installs.
   4. The VM might reboot in the first few minutes, after applying system/security updates.
   5. Run `sudo iiab` as many times as necessary, until it completes.  It might take 15 minutes, or it might take an hour or more — depending on CPU/bandwidth/disk and how you configured [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
   6. Finally, when you see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", take a photo of the on-screen [instructions](https://github.com/iiab/iiab-factory/blob/01765621774c37fc73c5ef96c226a375cd078db7/iiab#L582-L609).  See also: [Find the IP address of your [IIAB] Raspberry Pi](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) (these tips also help if your IIAB is not a Raspberry Pi!)
   7. Press Enter to reboot your IIAB (VM).
3. After a couple minutes, browse to your IIAB's IP address (from the photo you took) or try `http://box.local`.  With Multipass, you can also run `multipass list` on your computer to see the VM's IP address(es).  Then explore and [install content](https://wiki.iiab.io/go/FAQ#How_do_I_customize_my_Internet-in-a-Box_home_page%3F) onto your IIAB!

## :female_detective: Understanding Ansible

IIAB uses [Ansible](https://wiki.iiab.io/go/FAQ#What_is_Ansible_and_what_version_should_I_use%3F) to install and configure all software packages.  Ansible runs [playbooks](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks.html), which are human-readable instruction files in the [YAML](https://yaml.org/) format.  IIAB's playbooks are organized into [roles](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html): each role is a folder that contains everything needed to install and configure one app, service or stage of IIAB.  For example, here is part of the `1-prep` role (Stage 1):

```
├── roles
│   ├── 1-prep
│   │   ├── defaults
│   │   │   └── main.yml (default values of the role's variables; some are in /opt/iiab/iiab/vars/default_vars.yml instead; override either in /etc/iiab/local_vars.yml)
│   │   ├── README.adoc
│   │   ├── tasks
│   │   │   ├── main.yml (the steps that install this role, using Ansible modules)
│   │   │   └── ...
│   │   └── templates
│   │       ├── iiab.env.j2 (a text file that uses Jinja2 templating, e.g. {{ iiab_base }} is replaced by that Ansible variable's value)
│   │       └── ...
│   ├── 2-common
│   │   ├── README.adoc
│   │   ├── tasks
│   │   └── templates
```

Specifically, Ansible installs IIAB starting with 0-init, followed by Stages 1 to 9, and finally (unless you ask it not to!) the network role:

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

Click on any of the above, for a description of its purpose.

In summary, Ansible [gathers system info](https://github.com/iiab/iiab/blob/master/scripts/local_facts.fact) (using Ansible [facts](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_vars_facts.html)) to set Ansible variables, which guide IIAB's software installation process.  Execution follows a sequence of cascading steps:

1. The bash script [./iiab-install](https://github.com/iiab/iiab/blob/master/iiab-install) (in /opt/iiab/iiab) uses Ansible to run [/opt/iiab/iiab/iiab-stages.yml](https://github.com/iiab/iiab/blob/master/iiab-stages.yml)

2. `iiab-stages.yml` runs 0-init, then Stages 1 to 9 (these are the numbered directories above, in [/opt/iiab/iiab/roles](https://github.com/iiab/iiab/tree/master/roles)) and then the network role.  If the install is interrupted (by Internet glitches etc) just run it again: it skips the stages that are already complete, using a counter ("STAGE") in `/etc/iiab/iiab.env`.  (Aside: the [network](https://github.com/iiab/iiab/tree/master/roles/network) role can also later be run using [./iiab-network](https://github.com/iiab/iiab/blob/master/iiab-network))

3. Each stage is itself a role, with its own `tasks/main.yml` <!--(formerly &lt;role&gt;/meta/main.yml)--> that runs all the roles and tasks it needs.

Please refer to the [IIAB Architecture](https://github.com/iiab/iiab/wiki/IIAB-Architecture) and [IIAB Variables](https://github.com/iiab/iiab/wiki/IIAB-Variables) pages for more detail.

Please also review ["What is Ansible and what version should I use?"](https://wiki.iiab.io/go/FAQ#What_is_Ansible_and_what_version_should_I_use%3F) at [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ)

For details on how IIAB installs the very latest Ansible, see: [/opt/iiab/iiab/scripts/ansible](https://github.com/iiab/iiab/blob/master/scripts/ansible)

## :technologist: Low-Bandwidth Screen Sharing

Live collaboration with developing countries over low-bandwidth connections is possible!

Everyone will be able to type simultaneously in the same [Linux Terminal (command-line interface)](https://www.linuxjournal.com/content/linux-command-line-interface-introduction-guide).

Instructions:

1. Invite people to [ssh](https://www.baeldung.com/cs/ssh-intro) to your Internet-in-a-Box (IIAB).  If they're not on your local network, first set up [remote access](https://wiki.iiab.io/go/FAQ#How_can_I_remotely_manage_my_Internet-in-a-Box%3F).
   1. Everyone must log into the same account, to share the same screen session, e.g. username [iiab-admin](https://github.com/iiab/iiab/tree/master/roles/iiab-admin#readme).
   2. You can remind everyone who's already logged into your IIAB, by running:<br>`sudo wall "Hi everyone! Remember to log in as username iiab-admin"`
2. The [screen command](https://linuxize.com/post/how-to-use-linux-screen/) should already be installed.  But if not, run: `sudo apt install screen`
   - Later you might consider the more advanced features of [tmux](https://hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/) and/or [byobu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-byobu-for-terminal-management-on-ubuntu-16-04).
3. Run `screen -ls` to see if somebody else has already started a screen session:
   - If you DO see "There is a screen on:" (or "There are screens on:") then run `screen -x` to join a pre-existing screen session.
   - If you see "No Sockets found" then you are the 1st person to arrive — so run `screen` to start a screen session for everyone.
4. _Everybody who's connected can now type and run commands together!_
5. Type **Ctrl+a ?** for help.
   - If you want [tab completion](https://en.wikipedia.org/wiki/Command-line_completion) and [scrollback](https://unix.stackexchange.com/questions/40242/scroll-inside-screen-or-pause-output/40246#40246) during future screen sessions, run:
     ```
     cat >> ~/.screenrc <<< 'defshell -bash'
     cat >> ~/.screenrc <<< 'termcapinfo xterm* ti@:te@'
     ```
6. To leave the screen session without ending it, type **Ctrl+a d**.  To end it for everyone, run: `exit`
7. Optional: [advanced tips](https://gist.github.com/jctosta/af918e1618682638aa82)

## :bowtie: Report a Bug

Please post bug reports and feature requests to GitHub here:

https://github.com/iiab/iiab/issues _(click **New issue**)_

## :mechanic: Contributing

Contributions, field reports, and feature requests are WELCOME !

**_Please also see ["How can I help?"](https://wiki.iiab.io/go/FAQ#How_can_I_help%3F) at [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ) and consider [contacting us](https://wiki.iiab.io/go/FAQ#What_are_the_best_places_for_community_support%3F) directly, Thanks!_**

## :open_hands: Show Your Support

Give a ⭐️ (top of https://github.com/iiab/iiab) if you like this project!

## Acknowledgements

Profound thanks to [Arky](https://github.com/arky) who inspired and wrote the original [IIAB Contributors Guide](https://github.com/iiab/iiab/wiki/IIAB-Contributors-Guide) in 2017.