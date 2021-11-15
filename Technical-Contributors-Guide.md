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
* Virtual Machine
* Terminal
* Code Editor (optional)
