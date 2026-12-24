# Internet-in-a-Box (IIAB) Platforms

## Operating Systems

Read the [partition scheme](https://github.com/iiab/iiab/wiki/IIAB-Platforms#disk-partitioning) below.

Install a **minimal** OS, as the [Internet-in-a-Box (IIAB) installer](https://download.iiab.io) will add the packages you need.

1) **PLEASE CHOOSE ONE OF THESE 4 GNU/LINUX OS's:**  _(summarized at [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ) > ["What OS should I use?"](https://wiki.iiab.io/go/FAQ#What_OS_should_I_use%3F))_

   * **Raspberry Pi OS**</a>
     * <a name="raspios-13">[Raspberry Pi OS "Trixie" (64-bit)](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-64-bit)</a> <!-- http://raspbian.raspberrypi.org/raspbian/dists/trixie-staging/ --> was released 2025-10-01, based on Debian 13.  IIAB testing began in June 2025 ([#4058](https://github.com/iiab/iiab/issues/4058)).  (As originally announced [February 2022](https://www.raspberrypi.com/news/raspberry-pi-os-64-bit/), their 64-bit OS now works on Raspberry Pi Zero 2 W, 3, 3 B+, 4/400, 5/500/500+.)  It's available in a [Lite (headless)](https://downloads.raspberrypi.org/raspios_lite_arm64/images/) version or [with desktop](https://downloads.raspberrypi.org/raspios_arm64/images/), and has come a long way since its original [2020-05-28 beta](https://www.raspberrypi.org/forums/viewtopic.php?t=275370).
       * ADVANTAGES: ["48% faster"](https://www.phoronix.com/scan.php?page=article&item=raspberrypi-32bit-64bit) than 32-bit.  Your IIAB microSD card will also work in newer $15 Zero 2 W computers (if you don't overstress its 512MB RAM!)  Also, Calibre e-book software can be installed, making essential commands like [calibredb](https://manual.calibre-ebook.com/generated/en/calibredb.html) and [ebook-convert](https://manual.calibre-ebook.com/generated/en/ebook-convert.html) available to schools building thoughtful e-book collections (whereas it's [no longer possible](https://www.mobileread.com/forums/showthread.php?t=343422) to run `sudo apt install calibre` on 32-bit Raspberry Pi OS "Bullseye" and higher).
       * DISADVANTAGE: 64-bit IIAB microSD cards won't work in older 32-bit machines like the $10 Raspberry Pi Zero W.
       <!-- * Known Issue from 2020, that seems to be resolved as of April 2021: the Raspberry Pi's internal Wi-Fi hotspot may work initially, but later on web pages may load 10X or 100X more slowly (if at all) e.g. when using [firmware 7.45.18.0](https://github.com/iiab/iiab/issues/823#issuecomment-662285202) for 32 Wi-Fi client devices.  If you do not need more than ~6 Wi-Fi client devices, one possible workaround is to set `wifi_hotspot_capacity_rpi_fix: False` in [/etc/iiab/local_vars.yml](http://wiki.laptop.org/go/IIAB/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F), to instead use firmware 7.45.206 -> 7.45.229  _[#2422 (comment)](https://github.com/iiab/iiab/issues/2422#issuecomment-723350403)_ -->
       * HEADLESS OPTION: If you choose Raspberry Pi OS "Lite" (instead of "with desktop") and want to install IIAB using a WiFi connection to the Internet (instead of using an Ethernet cable to the Internet) here are instructions to [set up Wi-Fi up via the command-line](https://www.raspberrypi.org/documentation/computers/configuration.html#wireless-networking-command-line) &mdash; which expands on the [basic headless instructions](https://www.raspberrypi.org/documentation/computers/configuration.html#setting-up-a-headless-raspberry-pi).
       * HISTORICAL: Consider the [64-bit forum discussion](https://forums.raspberrypi.com/viewtopic.php?t=275372&sd=d) and IIAB install tips at [#2422](https://github.com/iiab/iiab/issues/2422).
     * [Raspberry Pi OS "Trixie" (32-bit)](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-32-bit) if you really want the original (slower!) Raspberry Pi OS:
       * ADVANTAGE: Your IIAB microSD card can work in older $10 Zero W computers (if you don't overstress its 512MB RAM!)
       * DISADVANTAGES: [JupyterHub and Calibre-Web](https://github.com/iiab/iiab/wiki/IIAB-8.0-Release-Notes#known-issues) cannot be installed as of November 2022.  Also, Calibre e-book utilities cannot be installed.  In addition, Node.js applications like Internet Archive, JupyterHub, Node-RED, PBX (Asterisk/FreePBX) and Sugarizer won't work on Raspberry Pi Zero W (ARMv6) if you installed Node.js while on RPi 3, 3 B+ (ARMv7) or RPi 4 (ARMv8).  Read IIAB's [Node.js tips](https://github.com/iiab/iiab/tree/master/roles/nodejs#raspberry-pi-zero-w-warning) if you want to try to make one of the apps work on Zero W.
     * WARNING: The Raspberry Pi's older NOOBS OS IS NOT SUPPORTED.
   * <a name="ubuntu-2604">[Ubuntu 26.04+](https://discourse.ubuntu.com/t/resolute-raccoon-release-schedule/47198)</a> LTS "Resolute Raccoon" originally released 2026-04-23, works well on [PC (amd64)](https://releases.ubuntu.com/26.04/) including Kolibri 0.19.5 and higher ([#4311](https://github.com/iiab/iiab/issues/4311)) — or more experimentally on [Raspberry Pi](https://ubuntu.com/download/raspberry-pi) ([tutorial](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi), [install guide](https://discourse.ubuntu.com/t/how-to-install-ubuntu-on-your-raspberry-pi/14660)). [#3662](https://github.com/iiab/iiab/issues/3662) [#4386](https://github.com/iiab/iiab/issues/4386)
     * If you absolutely must install IIAB using a Wi-Fi connection to the Internet (instead of an Ethernet cable to the Internet) then before you first boot Ubuntu on Raspberry Pi, you should: (A) Enter your building's Wi-Fi SSID and password using [Raspberry Pi Imager's OS Customisation (formerly known as Advanced Options)](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#3-using-advanced-options) (in the past they recommended editing the pre-existing network-config file, at the top-level of the microSD card).  (B) Boot the microSD card in your Raspberry Pi, [log in](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#4-boot-ubuntu-server), and run `sudo mv /etc/netplan/50-cloud-init.yaml /etc/netplan/02-iiab-config.yaml`.  (C) Finally, your IIAB should contain just these 2 files in /etc/netplan (ideally!) if you choose to abide by recommended norms &mdash; if so create/edit them (with your building's actual SSID and password) to appear as in these 2 examples:
       * `/etc/netplan/00-installer-config.yaml` or `/etc/netplan/01-iiab-config.yaml` should contain the "ethernets:" section:

         ```
         network:
           ethernets:
             eth0:
               dhcp4: yes
               optional: true
         ```
         (You might need to change `eth0` above, to the actual Ethernet interface name shown by the `ip addr` command.  ALSO PLEASE READ [#3385](https://github.com/iiab/iiab/issues/3385#issuecomment-1263791330) CAREFULLY, IF ATTACHING AN EXTERNAL WIFI DEVICE!)
       * `/etc/netplan/02-iiab-config.yaml` should contain the "wifis:" section &mdash; populated with your building's actual WiFi-to-Internet SSID and password:
         ```
         network:
           wifis:
             wlan0:
               dhcp4: true
               optional: true
               access-points:
                 ACTUAL-SSID:
                   password: ACTUAL-PASSWORD
         ```
         (You might need to change `wlan0` above, to the actual Wi-Fi interface name shown by the `ip addr` command.)
       * Learn more at: [IIAB Networking > Netplan](https://github.com/iiab/iiab/wiki/IIAB-Networking#10-netplan)
     * KA Lite is not feasible, as a Python 2 virtualenv appears no longer practical. Please consider [Kolibri](https://github.com/iiab/iiab/tree/master/roles/kolibri#kolibri-readme) instead: [#3733](https://github.com/iiab/iiab/issues/3733) [#3776](https://github.com/iiab/iiab/pull/3776)
     * Beware Munin might not start until reboot on Raspberry Pi's especially, complicating your IIAB install.  Similar to what was first observed on Debian 12 and Ubuntu 23.04: [#3434](https://github.com/iiab/iiab/issues/3434)
   * <a name="linuxmint-27">[Linux Mint 27 "Adrien"](https://www.linuxmint.com/rel_adrien.php)</a> was released [2026-12-18](https://blog.linuxmint.com/) and is now supported ([download](https://linuxmint.com/download.php), [what's new](https://www.linuxmint.com/rel_adrien_whatsnew.php), [security updates until April 2031](https://www.linuxmint.com/download_all.php)).  Choose this (OS is built on Ubuntu 26.04 LTS) if your community needs a graphical desktop on the very same machine as Internet-in-a-Box!  Please report any issues here: [#4624](https://github.com/iiab/iiab/issues/4624)
     * KA Lite is not feasible, as a Python 2 virtualenv appears no longer practical. Please consider [Kolibri](https://github.com/iiab/iiab/tree/master/roles/kolibri#kolibri-readme) instead: [#3733](https://github.com/iiab/iiab/issues/3733) [#3776](https://github.com/iiab/iiab/pull/3776)
   * <a name="debian-13">[Debian 13 "Trixie"](https://www.debian.org/releases/trixie/)</a> was released [2025-08-09](https://www.debian.org/News/2025/20250809) and works well ([download](https://www.debian.org/download), [other](https://www.debian.org/distrib/) [options](https://www.debian.org/devel/debian-installer/), [release notes](https://www.debian.org/releases/trixie/release-notes/), [what's new](https://wiki.debian.org/NewInTrixie), [micronews](https://micronews.debian.org/)).  <!-- [release notes](https://www.debian.org/releases/stable/releasenotes), [release timeline](https://release.debian.org/trixie/freeze_policy.html), [draft release notes](https://www.debian.org/releases/testing/releasenotes)) -->  <!-- is Debian's testing branch.  Its final release is expected mid-2023.  [Daily builds](http://cdimage.debian.org/cdimage/daily-builds/daily/arch-latest/amd64/) are available for amd64. -->  _CAUTION: Debian Edu (Skolelinux, [#2831](https://github.com/iiab/iiab/issues/2831)) is not supported at this time._  [#3399](https://github.com/iiab/iiab/issues/3399) 

2) **The following OS's are THEORETICALLY POSSIBLE, but may require extensive babysitting to get right:** _(modify [/opt/iiab/iiab/scripts/local_facts.fact](https://github.com/iiab/iiab/blob/master/scripts/local_facts.fact#L97-L109) Lines 97-109 if necessary)_

   * <a name="ubuntu-2610">[Ubuntu 26.10 "Stonking Stingray"](https://launchpad.net/ubuntu/stonking)</a> was released on [2026-10-15](https://documentation.ubuntu.com/release-notes/26.10/schedule/) ([release notes](https://documentation.ubuntu.com/release-notes/26.10/), [bugs](https://bugs.launchpad.net/ubuntu)) and should work with IIAB, on PCs and VMs especially, but be wary of: [#4060](https://github.com/iiab/iiab/issues/4060)
     * More experimentally, IIAB should also be installed on Ubuntu 26.10 on [Raspberry Pi](https://ubuntu.com/download/raspberry-pi) pre-releases, especially if your Raspberry Pi has 4+ GB RAM ([tutorial](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi), [install guide](https://discourse.ubuntu.com/t/how-to-install-ubuntu-server-on-your-raspberry-pi/14660)).
   * <a name="ubuntu-2704">[Ubuntu 27.04 "Tenacious T-rex"](https://launchpad.net/ubuntu/tenacious)</a> should be released on [2027-04-22](https://documentation.ubuntu.com/release-notes/27.04/schedule/) ([release notes](https://documentation.ubuntu.com/release-notes/27.04/), [bugs](https://bugs.launchpad.net/ubuntu)) and should work with IIAB, on PCs and VMs especially, but be wary of: [#4060](https://github.com/iiab/iiab/issues/4060)
     * Starting around early December 2026, pre-release "daily" builds should begin to be installable as [Multipass VM's](https://canonical.com/multipass) &mdash; or download an ISO-or-similar to install onto a regular PC ([server live](https://cdimage.ubuntu.com/ubuntu-server/tenacious/daily-live/current/), [server preinstalled](https://cdimage.ubuntu.com/ubuntu-server/tenacious/daily-preinstalled/current/), [desktop live](https://cdimage.ubuntu.com/ubuntu/tenacious/daily-live/current/), [desktop preinstalled (still not available as of 2026-12-01 but hopefully soon!)](https://cdimage.ubuntu.com/ubuntu/tenacious/daily-preinstalled/current/)).
     * More experimentally, IIAB should also be installed on Ubuntu 27.04 on [Raspberry Pi](https://ubuntu.com/download/raspberry-pi) pre-releases, especially if your Raspberry Pi has 4+ GB RAM ([tutorial](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi), [install guide](https://discourse.ubuntu.com/t/how-to-install-ubuntu-server-on-your-raspberry-pi/14660)).
   * <a name="debian-14">[Debian 14 "Forky"](https://www.debian.org/releases/forky/)</a> should work even prior to its final release expected mid-2027 ([pre-release download options](https://www.debian.org/devel/debian-installer/), [release notes](https://www.debian.org/releases/forky/release-notes/), [micronews](https://micronews.debian.org/)).  <!-- [download](https://www.debian.org/download), [other](https://www.debian.org/distrib/) [release notes](https://www.debian.org/releases/stable/releasenotes), [what's new](https://wiki.debian.org/NewInTrixie), [release timeline](https://release.debian.org/forky/freeze_policy.html), [draft release notes](https://www.debian.org/releases/testing/releasenotes)) -->  <!-- is Debian's testing branch.  Its final release is expected mid-2023.  [Daily builds](http://cdimage.debian.org/cdimage/daily-builds/daily/arch-latest/amd64/) are available for amd64. -->  _CAUTION: Debian Edu (Skolelinux, [#2831](https://github.com/iiab/iiab/issues/2831)) is not supported at this time._  [#3736](https://github.com/iiab/iiab/issues/3736)
     * Manually adding the line `VERSION_ID="14"` to `/etc/os-release` is no longer necessary before installing IIAB, as of December 2026: [PR #4634](https://github.com/iiab/iiab/pull/4634)
     * As of 2026-12-01, MariaDB was not starting, until manually adding these lines to `/etc/apparmor.d/mariadbd` :
       ```
       # Allow systemd notify messages
       /run/systemd/notify w,
       /run/systemd/private rw,
       ```
       (followed by running `apparmor_parser -C -r /etc/apparmor.d/mariadbd` and `systemctl restart mariadb`)
     * As of 2026-12-01, MediaWiki was not installing until changing `--dbserver="localhost"` to `--dbserver="127.0.0.1"` in /opt/iiab/iiab/roles/mediawiki/tasks/install.yml
     * As of 2026-12-01, a LARGE-sized IIAB install required setting `cups_enabled: False` and `mosquitto_enabled: False` and `nextcloud_install: False` and `nextcloud_enabled: False` and `kolibri_install: False` and `kolibri_enabled: False` in /etc/iiab/local_vars.yml
   * <a name="raspios-14">Raspberry Pi OS 14 "Forky" (based on Debian 14)</a> does not yet offer downloadable images, as of 2026-12-24.  Adventurous testers can try upgrading a spare Raspberry Pi OS "Trixie" microSD card, using Raspberry Pi's early [apt repository for "Forky"](https://archive.raspberrypi.org/debian/dists/forky/) _(At Your Own Risk!)_  [PR #4634](https://github.com/iiab/iiab/pull/4634)
     * Expect issues similar to those of Debian 14 (above): [#4591](https://github.com/iiab/iiab/issues/4591)
   * "Pure Debian" for Raspberry Pi: https://raspi.debian.net _(At Your Own Risk!)_
   * [Debian "Sid"](https://wiki.debian.org/DebianUnstable) for developers _(At Your Own Risk!)_

3) **The following OS's are NO LONGER RECOMMENDED at this time:**

   * <a name="ubuntu-2404">[Ubuntu 24.04.4+](https://launchpad.net/ubuntu/noble)</a> LTS ["Noble Numbat"](https://discourse.ubuntu.com/t/noble-numbat-release-notes/39890) originally released 2024-04-25, worked well on [PC (amd64)](https://releases.ubuntu.com/24.04/), or more experimentally on [Raspberry Pi](https://ubuntu.com/download/raspberry-pi) ([tutorial](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi), [install guide](https://discourse.ubuntu.com/t/how-to-install-ubuntu-on-your-raspberry-pi/14660)). [#3662](https://github.com/iiab/iiab/issues/3662)
   * <a name="linuxmint-22">[Linux Mint 22.x](https://linuxmint.com/)</a> <!--https://linuxmint.com/rel_ulyana_cinnamon.php--> ([download](https://www.linuxmint.com/download_all.php), [blog](https://blog.linuxmint.com/)) worked very well (OS is built on Ubuntu 24.04 LTS) but is no longer supported.  Please use [Linux Mint 27](#linuxmint-27) instead!
     * KA Lite is not feasible, as a Python 2 virtualenv appears no longer practical. Please consider [Kolibri](https://github.com/iiab/iiab/tree/master/roles/kolibri#kolibri-readme) instead: [#3733](https://github.com/iiab/iiab/issues/3733) [#3776](https://github.com/iiab/iiab/pull/3776)
   * <a name="trisquel-12">[Trisquel 12 "Ecne"](https://trisquel.info/)</a> (OS is built on Ubuntu 24.04 LTS) was released [2026-04-11](https://trisquel.info/en/trisquel-120-ecne-release-announcement) ([ISOs](https://cdbuilds.trisquel.org/ecne/), [Test ISOs](https://devel.switnet.org/test-isos/)). [PR #4014](https://github.com/iiab/iiab/pull/4014)
     * _IIAB support for [Trisquel GNU/Linux](https://trisquel.info) (endorsed by the Free Software Foundation) is on hold, until pre-releases of Trisquel 13 become available (hopefully in 2027!)_
   * <a name="ubuntu-2510">[Ubuntu 25.10 "Questing Quokka"](https://launchpad.net/ubuntu/questing)</a> was [released](https://canonical.com/blog/canonical-releases-ubuntu-25-10-questing-quokka) as expected on [2025-10-09](https://discourse.ubuntu.com/t/questing-quokka-release-schedule/36462) ([roadmap](https://discourse.ubuntu.com/t/ubuntu-desktop-25-10-the-questing-quokka-roadmap/61159), [release notes](https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220), [bugs](https://bugs.launchpad.net/ubuntu/questing)) and can work with IIAB, on PCs and VMs especially, but be wary of: [#4060](https://github.com/iiab/iiab/issues/4060)
     * In short, as of Ubuntu 25.10's release day (2025-10-09), coreutils bugs and other serious bugs remain (e.g. with the Linux date command!) — so after you launch IIAB's 1-line installer (`curl iiab.io/install.txt | bash`), please remember to manually run `sudo iiab` repeatedly — being patient as you work through these lingering glitches & interruptions. 🙏
   * <a name="ubuntu-2504">[Ubuntu 25.04](https://releases.ubuntu.com/25.04/)</a> ["Plucky Puffin"](https://launchpad.net/ubuntu/plucky) released [2025-04-17](https://discourse.ubuntu.com/t/plucky-puffin-release-schedule/) ([roadmap](https://discourse.ubuntu.com/t/ubuntu-foundations-25-04-plucky-puffin-roadmap/50695), [release notes](https://discourse.ubuntu.com/t/plucky-puffin-release-notes/), [bugs](https://bugs.launchpad.net/ubuntu/plucky)):
     * More experimentally, IIAB can also be installed on Ubuntu 25.04 on [Raspberry Pi](https://ubuntu.com/download/raspberry-pi), especially if your Raspberry Pi has 4+ GB RAM ([tutorial](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi), [install guide](https://discourse.ubuntu.com/t/how-to-install-ubuntu-server-on-your-raspberry-pi/14660)).
     * Transmission 4.x does not currently work, regardless whether compiled (set `transmission_compile_latest: True` in /etc/iiab/local_vars.yml) or installed via apt: [#3756](https://github.com/iiab/iiab/issues/3756)
   * <a name="raspios-12">Raspberry Pi OS "Bookworm" (based on Debian 12)</a> e.g. [64-bit with desktop](https://downloads.raspberrypi.com/raspios_arm64/images/) or [32-bit Lite](https://downloads.raspberrypi.com/raspios_lite_armhf/images/) if absolutely necessary.  Touch-ups were added 2023-10-14 ([PR #3660](https://github.com/iiab/iiab/pull/3660) to resolve systemd-resolved issue [#3657](https://github.com/iiab/iiab/issues/3657)) after the the OS was officially released.
   * <a name="debian-12">[Debian 12 "Bookworm"](https://www.debian.org/releases/bookworm/)</a> was released [2023-06-10](https://www.debian.org/News/2023/20230610): [#3399](https://github.com/iiab/iiab/issues/3399) 
   * <a name="ubuntu-2410">[Ubuntu 24.10](https://launchpad.net/ubuntu/oracular)</a> "Oracular Oriole" was released [2024-10-10](https://discourse.ubuntu.com/t/oracular-oriole-release-schedule/36460) ([release notes](https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878), [installation](https://releases.ubuntu.com/24.10/)):
     * More experimentally, IIAB can also be installed on Ubuntu 24.10 on [Raspberry Pi](https://ubuntu.com/download/raspberry-pi), especially if your Raspberry Pi has 4+ GB RAM ([tutorial](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi), [install guide](https://discourse.ubuntu.com/t/how-to-install-ubuntu-server-on-your-raspberry-pi/14660)).
     * KA Lite is not feasible, as a Python 2 virtualenv appears no longer practical. Please consider [Kolibri](https://github.com/iiab/iiab/tree/master/roles/kolibri#kolibri-readme) instead: [#3733](https://github.com/iiab/iiab/issues/3733) [#3776](https://github.com/iiab/iiab/pull/3776)
     * Transmission 4.x does not currently work, regardless whether compiled (set `transmission_compile_latest: True` in /etc/iiab/local_vars.yml) or installed via apt: [#3756](https://github.com/iiab/iiab/issues/3756)
   * <a name="linuxmint-21">[Linux Mint 21.3+](https://www.linuxmint.com/rel_vanessa_cinnamon_whatsnew.php)</a> <!--https://linuxmint.com/rel_ulyana_cinnamon.php--> works very well (OS is built on Ubuntu 22.04) if your community needs a graphical desktop on the very same machine as Internet-in-a-Box: _[PR #2483](https://github.com/iiab/iiab/pull/2483), [PR #2501](https://github.com/iiab/iiab/pull/2501), [PR iiab/iiab-admin-console#336](https://github.com/iiab/iiab-admin-console/pull/336)_.
   * <a name="ubuntu-2204">[Ubuntu 22.04 LTS](https://releases.ubuntu.com/22.04/)</a> "Jammy Jellyfish" released 2022-04-21 ([release notes](https://discourse.ubuntu.com/t/jammy-jellyfish-release-notes/24668)) works well on PC, or more experimentally on [Raspberry Pi](https://ubuntu.com/download/raspberry-pi) ([tutorial](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi), [install guide](https://discourse.ubuntu.com/t/how-to-install-ubuntu-on-your-raspberry-pi/14660)).
   * <a name="ubuntu-2310">[Ubuntu 23.10](https://www.omgubuntu.co.uk/2023/10/ubuntu-23-10-new-features-download-link)</a> "Mantic Minotaur" ([release notes](https://discourse.ubuntu.com/t/mantic-minotaur-release-notes/35534)) was released 2023-10-12 and works well with IIAB on PCs and VMs especially, if you avoid Lokole ([#3528](https://github.com/iiab/iiab/issues/3528)).
     * More experimentally, IIAB can also be installed on Ubuntu 23.10 on [Raspberry Pi](https://ubuntu.com/download/raspberry-pi), especially if your Raspberry Pi has 4+ GB RAM ([tutorial](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi), [install guide](https://discourse.ubuntu.com/t/how-to-install-ubuntu-on-your-raspberry-pi/14660), [wiki](https://wiki.ubuntu.com/ARM/RaspberryPi)).
     * Beware Munin might not start until reboot on Raspberry Pi's especially, complicating your IIAB install.  Similar to what was first observed on Debian 12 and Ubuntu 23.04: [#3434](https://github.com/iiab/iiab/issues/3434)
   * <a name="raspios-11">Raspberry Pi OS "Bullseye" (based on Debian 11)</a> e.g. [64-bit with desktop](https://downloads.raspberrypi.com/raspios_arm64/images/) or [32-bit Lite](https://downloads.raspberrypi.com/raspios_lite_armhf/images/) if absolutely necessary.
   * [Raspberry Pi Desktop](https://www.raspberrypi.com/software/raspberry-pi-desktop/) for PC a.k.a. [Debian Bullseye with Raspberry Pi Desktop](https://downloads.raspberrypi.org/rpd_x86/images/) _(for PC, x86_64 VM, or Mac)_ will NOT work with modern Node.js apps — as a result of this distro's hybrid 32-bit and 64-bit CPU arch legacy (specifically, i386-instead-of-amd64 versions of python3 packages) which lead to serious Node.js 10.x problems across the board.  Sugarizer can be made to work if absolutely necessary.  But this is ENTIRELY AT YOUR OWN RISK.  Extensive details written up on 2021-07-21: [#2873](https://github.com/iiab/iiab/issues/2873)
     * Manually install Node.js and npm, running these 2 lines as root: (for roles/internetarchive, roles/jupyterhub, roles/nodered, roles/pbx i.e. Asterisk/FreePBX and/or roles/sugarizer)
       * sudo apt install nodejs npm &nbsp;&nbsp; # Installs Node.js 10.x.y (for now &mdash; 12.x.y, 14.x.y, 16.x.y, 18.x.y or 20.x.y later?) and npm 7.x.y (for now)
       * sudo echo 'nodejs_installed: True' >> /etc/iiab/iiab_state.yml
   * <a name="debian-11">[Debian 11 (Bullseye)](https://www.debian.org/releases/bullseye/)</a>, as was released [2021-08-14](https://www.debian.org/News/2021/20210814) ([download](https://www.debian.org/download), <!-- (https://www.debian.org/releases/bullseye/debian-installer/) --> [release notes](https://www.debian.org/releases/bullseye/amd64/release-notes/)).  <!--is "fully frozen" since [2021-07-17](https://lists.debian.org/debian-devel-announce/2021/07/msg00002.html) and its final release is scheduled for [2021-08-14](https://release.debian.org/).  Please try a [daily build](http://cdimage.debian.org/cdimage/daily-builds/daily/arch-latest/amd64/) for amd64:--> <!--(1) Prior to the OS's final release, you might need to add the line `VERSION_ID="11"` to `/etc/os-release` (2) That should do it, but additional-->  Install tips are at [PR #2582](https://github.com/iiab/iiab/pull/2582) (since Oct 2020) and [#2749](https://github.com/iiab/iiab/issues/2749) (since Apr 2021).
     * _CAUTION: Support for this OS's PHP 7.4 [ended](https://www.php.net/eol.php) on [2022-11-03](https://www.php.net/releases/). [#3467](https://github.com/iiab/iiab/issues/3467)_
     * _CAUTION: Debian Edu (Skolelinux, [#2831](https://github.com/iiab/iiab/issues/2831)) is not supported at this time._
   * <a name="ubuntu-2304">[Ubuntu 23.04](https://www.omgubuntu.co.uk/2022/11/download-ubuntu-23-04-daily-builds)</a> ([Lunar](https://discourse.ubuntu.com/t/lunar-lobster-release-schedule/27284) [Lobster](https://www.phoronix.com/news/Ubuntu-23.04-Lunar-Lobster)) ([release notes](https://discourse.ubuntu.com/t/lunar-lobster-release-notes/31910)) was released [2023-04-20](https://wiki.ubuntu.com/Releases#Future) for [PC (amd64)](https://releases.ubuntu.com/23.04/), and more experimentally for [Raspberry Pi](https://ubuntu.com/download/raspberry-pi) ([tutorial](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi), [install guide](https://discourse.ubuntu.com/t/how-to-install-ubuntu-on-your-raspberry-pi/14660), [wiki](https://wiki.ubuntu.com/ARM/RaspberryPi)).
     * INSTALL TIPS, very similar to Debian 12: [#3399](https://github.com/iiab/iiab/issues/3399)
   * [Ubuntu 22.10 (Kinetic Kudu)](https://www.omgubuntu.co.uk/2022/08/ubuntu-22-10-release-new-features) ([release notes](https://discourse.ubuntu.com/t/kinetic-kudu-release-notes/27976)) was released [2022-10-20](https://wiki.ubuntu.com/Releases#Current) for [PC (amd64)](https://releases.ubuntu.com/22.10/), and more experimentally for [Raspberry Pi](https://ubuntu.com/download/raspberry-pi) ([tutorial](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi), [install guide](https://discourse.ubuntu.com/t/how-to-install-ubuntu-on-your-raspberry-pi/14660), [wiki](https://wiki.ubuntu.com/ARM/RaspberryPi)).
     * 2022-10-24 INSTALL TIPS: [#3343](https://github.com/iiab/iiab/issues/3343) [#3408](https://github.com/iiab/iiab/issues/3408)
   * [Ubuntu 20.04.5+](https://wiki.ubuntu.com/FocalFossa/ReleaseNotes) LTS (Focal Fossa) on [PC (amd64)](https://releases.ubuntu.com/20.04/), or more experimentally on [Raspberry Pi](https://ubuntu.com/download/raspberry-pi) ([tutorial](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi), [install guide](https://discourse.ubuntu.com/t/how-to-install-ubuntu-on-your-raspberry-pi/14660), [wiki](https://wiki.ubuntu.com/ARM/RaspberryPi)).
     * REQUIRED: Manually revert `plocate` to `mlocate` in `/opt/iiab/iiab/roles/2-common/tasks/packages.yml` [#3365](https://github.com/iiab/iiab/pull/3365) [#3377](https://github.com/iiab/iiab/pull/3377)
   * [Linux Mint 20](https://linuxmint.com/edition.php?id=281)
     * REQUIRED: Manually revert `plocate` to `mlocate` in `/opt/iiab/iiab/roles/2-common/tasks/packages.yml` [#3365](https://github.com/iiab/iiab/pull/3365) [#3377](https://github.com/iiab/iiab/pull/3377)
   * [Ubuntu 21.10 (Impish Indri)](https://discourse.ubuntu.com/t/impish-indri-release-notes/21951) was released 2021-10-14 ([download](https://releases.ubuntu.com/21.10/)).  Ubuntu End-of-Life for this non-LTS OS is July 2022.  Install tips: [#2818](https://github.com/iiab/iiab/issues/2818)
   * [Raspberry Pi OS "Buster"](https://www.raspberrypi.com/news/buster-the-new-version-of-raspbian/) was released 2019-06-25.
   * [Ubuntu 21.04 (Hirsute Hippo)](https://releases.ubuntu.com/21.04/) also includes [Raspberry Pi installers](https://ubuntu.com/download/raspberry-pi).  Ubuntu End-of-Life for this non-LTS OS is January 2022.  Install tips may be found at [PR #2635](https://github.com/iiab/iiab/pull/2635) and [#2744](https://github.com/iiab/iiab/issues/2744).
   * [Debian 10](https://www.debian.org/releases/buster/) "Buster" LTS on AMD64 ([installer](https://www.debian.org/releases/buster/debian-installer/), [#1387 install tips](https://github.com/iiab/iiab/issues/1387))
   * [Raspberry Pi OS (Legacy)](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-legacy), based on Debian 10 "Buster".
   * [Ubuntu 20.10 (Groovy Gorilla)](https://releases.ubuntu.com/20.10/) (64-bit, Server or Desktop) [for Raspberry Pi](https://ubuntu.com/download/raspberry-pi):
     * Ubuntu End-of-Life for this non-LTS OS was July 2021.
     * Known Issue: Ubuntu Desktop 20.10 will fail to allow client devices to connect to (e.g. Raspberry Pi's) internal hotspot.  As of 2020-11-13, a temporary workaround is to edit `/etc/default/networkd-dispatcher` to read just `networkd_dispatcher_args=""` and run `sudo ip link set ap0 up` 
 _[#2585](https://github.com/iiab/iiab/issues/2585)_
     * 64-bit Ubuntu MATE 20.10 (graphical desktop) appears to work surprisingly well: _[#2585 (comment)](https://github.com/iiab/iiab/issues/2585#issuecomment-729768755)_
     * See possible residual issue(s) with Bluetooth, MongoDB and NetworkManager: _[#2585](https://github.com/iiab/iiab/issues/2585)_
   * [Ubuntu 18.04](http://releases.ubuntu.com/18.04/) LTS on AMD64.  _WARNINGS: (A) IIAB's [1-line installer](https://download.iiab.io) must be run as root!  (B) Packages like MediaWiki 1.35 LTS will fail, as Ubuntu 18.04's PHP 7.2 is too old._
   * <a name="ubermix-4">[Ubermix 4.x](https://wiki.ubermix.org/index.php?title=Ubermix_Changelog)</a> based on Ubuntu 18.04
     * Create a USB stick (USB drive >= 4GB will suffice initially) to install Ubermix 4.x. Download the latest from http://ubermix.org/files.html and follow the instructions at http://ubermix.org/download.html
     * Read the "Customization Overview" section here: http://ubermix.org/customization.html. This is important information to understand.
     * Use your Ubermix USB install stick to do an ADVANCED install of Ubermix 4.x on your designated computer (turn off UEFI in its BIOS if possible) following the instructions under "Installing on your System" here: http://ubermix.org/download.html
       * You need to shrink the /home partition to make room for content to be stored in /library.  Change partition sizes by selecting Option 2 ("Advanced image") to set a larger size for the Default System partition (/dev/ext2) and/or larger size for the User Changes partition (/dev/ext3). You will be prompted to manually enter in partition sizes.
         * e.g. for an 80GB hard drive, consider 12GB (default) for the Default System partition and 50GB for the User Changes partition (IF /library IIAB content will be stored in the User Changes partition, wiped during factory reset reverts). You can adjust the partition sizes as necessary based on your hard drive size and content size needs.
         * e.g. consider reversing this: 50GB for the Default System partition and 12GB for the User Changes partition (IF /library IIAB content will be stored in the Default System partition, to protect it from factory reset reverts)
       * Ubermix will install in ~5 or so minutes.
     * Once Ubermix is installed and you are logged in, confirm the partitions are as you expect by opening up the Terminal and entering "df -h". Proceed if all is as expected. 
     * Turn off aufs (UnionFS). Follow steps #2-6 under the "Rebuilding the Base Image" section here: http://ubermix.org/customization.html 
     * Congratulations, you are now ready to install IIAB.
     * Install curl, by manually running: sudo apt install curl
     * Run IIAB's 1-line installer: https://download.iiab.io
     * Turn aufs (UnionFS) back on.
     * Consider building a USB stick to install everything at once onto other laptops/desktops, reading "Rebuilding the Base Image" in http://www.ubermix.org/customization.html ("5. Expert Options", then "1. Update the image on the key using this machine as a model")
   * [Ubuntu Server 19.10.1 for Raspberry Pi](https://ubuntu.com/download/raspberry-pi) released 2019-12-05 ([docs](https://wiki.ubuntu.com/ARM/RaspberryPi), [downloads](http://cdimage.ubuntu.com/releases/19.10.1/release/)).  Stick with the 32-bit version for now, until 64-bit Kiwix support appears ([kiwix/kiwix-build#396](https://github.com/kiwix/kiwix-build/issues/396)).  Please do not install or enable Sugarizer in /etc/iiab/local_vars.yml as this OS lacks MongoDB.
   * [Ubuntu 19.10](http://releases.ubuntu.com/19.10/) Eoan Ermine:
     * [Server & Desktop editions for AMD64](http://cdimage.ubuntu.com/releases/19.10/release/), released 2019-10-17 <!--([server](http://cdimage.ubuntu.com/ubuntu-server/daily/current/) or [desktop](http://cdimage.ubuntu.com/daily-live/current/))-->
       * Install Tips: _[#2003](https://github.com/iiab/iiab/issues/2003)_
   * [Debian 9.x](https://www.debian.org/releases/stretch/) "Stretch" LTS
   * [CentOS 7.x](https://www.centos.org/download/) LTS
   * [Ubuntu 16.04](http://releases.ubuntu.com/16.04/) LTS
   * [Debian 8.x](https://www.debian.org/releases/jessie/debian-installer/) "Jessie" LTS
   * [Fedora 18 (32-bit)](http://wiki.laptop.org/go/Releases) for legacy support of One Laptop per Child's (OLPC) XO laptops

_**[Contact us](https://wiki.iiab.io/go/FAQ#What_are_the_best_places_for_community_support%3F) if you can help, as [user-driven testing & co-design are greatly appreciated,](https://internet-in-a-box.org/contributing.html) strengthening everyone's community product!**_

### /etc/apt/trusted.gpg Legacy Keyring Warnings

These warnings are harmless, but FYI if you've installed IIAB Apps like Sugarizer or Internet Archive, then commands like `apt update` will warn you every time: "Key is stored in legacy trusted.gpg keyring (/etc/apt/trusted.gpg), see the DEPRECATION section in apt-key(8) for details."

* Subsequent runs of `sudo iiab` are no longer blocked (by `apt update` warnings about `/etc/apt/trusted.gpg`) as of November 2022, thanks to [PR iiab/iiab-factory#236](https://github.com/iiab/iiab-factory/pull/236).
* Still, if you want to eliminate these apt warnings after installing Sugarizer (and hence MongoDB), run:
  ```
  apt-key list
  rm /etc/apt/sources.list.d/mongodb-org.list
  apt-key del 90CF B1F5
  ```
  It will delete the key and warn you:
  ```
  Warning: apt-key is deprecated. Manage keyring files in trusted.gpg.d instead (see apt-key(8)).
  ```
* Likewise if you installed [roles/internetarchive](https://github.com/iiab/iiab/tree/master/roles/internetarchive) and hence yarn (e.g. as part of a [LARGE-sized](https://wiki.iiab.io/go/FAQ#What_services_(IIAB_apps)_are_suggested_during_installation%3F) IIAB install), you can run:
  ```
  rm /etc/apt/sources.list.d/yarn.list
  apt-key del 86E5 0310
  ```
<!-- * As of 2021-11-25, http://box.lan/lokole showed "502 Bad Gateway" : [#3047](https://github.com/iiab/iiab/issues/3047) -->

## Hardware Platforms

Theoretically [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org) should run on any machine that can run Ubuntu, Debian or close derivatives (like Raspberry Pi OS, Linux Mint, Ubermix, etc).<!--  CentOS 7 and Fedora are not nearly as well supported, as of February 2019 ([#1434](https://github.com/iiab/iiab/issues/1434)).-->

In practice, IIAB has been tested on the platforms and configurations below.  For more detail, see ["What hardware should I use?"](https://wiki.iiab.io/go/FAQ#What_hardware_should_I_use%3F) within [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ)

#### Raspberry Pi 3, 3 B+, 4 or 400

2GB RAM (or higher) is preferred, but 1 GB RAM (or even 512 MB RAM) can still work on a Raspberry Pi if you carefully build your IIAB without too many apps/services, right-sized for a small community's needs.

Typically a microSD card of 32, 64, 128 or 256 GB will be used, though SSD's have been tested experimentally.  Also the Raspberry Pi's 4 USB ports can allow for Ethernet dongles, external Wi-Fi, and possibly additional storage.

(And after building your Internet-in-a-Box microSD in a Raspberry Pi 3, 3 B+, 4 or 400, also consider testing it within the amazing/tiny 512MB Raspberry Pi Zero W, sometimes available for [as little as $3.14 at Micro Center](http://www.microcenter.com/product/486575/zero_w) stores in the USA.  Likewise consider the much faster [$15 Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) released on 2021-10-28.)

#### Intel NUC and Gigabyte BRIX

Mini PC's also include MSI and Zotac etc, typically configured with 4 to 8 GB RAM and a 1TB internal hard disk, or 200+ GB SSD.  Most models have a minimum of four USB ports and some have an internal Wi-Fi adapter.

#### Other Recent Intel/AMD Computers

A number of implementers have successfully deployed IIAB on late model desktop and laptop computers.

#### VirtualBox VM

Virtual machines (VM's) with varying configurations, especially Ubuntu and Debian, are often used for testing and proofs-of-concept.

#### OLPC XO-1.5, XO-1.75, XO-4

In the past, IIAB was run on One Laptop Per Child (OLPC) laptops, typically with an SD card of 32, 64, or 128 GB, e.g. with a subset of the content found on machines with more storage, or with an external hard drive.

FYI this used Fedora 18, building on the [OLPC OS](http://wiki.laptop.org/go/Releases).

## Disk Partitioning

Disable UEFI in your computer's BIOS if possible!

It's critical to avoid a large /home partition, so there's room to add content (in /library).  Pay close attention while installing your OS (Ubuntu, Debian etc).  You should remove (or dramatically shrink) this /home partition, if your Linux distro insists on creating one.

On a 1+ TB disk, we recommend the following 2-to-4 partitions, such as: (traditionally we use standard partitioning, but now increasingly LVM partitioning is also possible)
* /boot - 500 MB
* swap - 2 GB (optional partition, set this to your RAM size, or create a swap file if you prefer)
* / - 50 GB
* /library - the remainder (optional partition, can protect your content during major upgrades)

On smaller disks and SD cards, also consider:
1) reducing (or altogether eliminating) the swap partition &mdash; see variable `pi_swap_file_size` in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
2) avoiding a separate partition for /library &mdash; far better to keep your content directory (/library) within the main partition!

## Network Adapters

Each of the above devices may have one or more network adapters.  These may be internal Ethernet, internal or external Wi-Fi, or Ethernet dongles.  The role the server is able to play in the [network](https://github.com/iiab/iiab/wiki/IIAB-Networking) will depend on what adapters and connections it has.

#### Sample Gateway Configurations

* WAN on internal Wi-Fi and LAN on internal Ethernet
* WAN on internal Ethernet and LAN on internal or external Wi-Fi as Access Point
* WAN on Ethernet dongle and LAN on internal Ethernet with optional bridged internal/external Wi-Fi as Access Point

#### Sample Appliance Configurations

* Internal Wi-Fi connected to an existing LAN
* Internal Ethernet connected to an existing LAN
* Ethernet dongle connected to an existing LAN