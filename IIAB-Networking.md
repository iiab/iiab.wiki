# Internet-in-a-Box (IIAB) Networking

## Simple Option: Learning Hotspot Inside

<u>If your Internet-in-a-Box (IIAB) device contains Wi-Fi hardware capable of AP mode</u> ([Access Point mode](https://wiki.iiab.io/go/FAQ#Can_I_create_a_Wi-Fi_hotspot_using_an_old_laptop%3F), e.g. to broadcast to many students) it's likely already working as a [**Learning Hotspot**](https://internet-in-a-box.org/) for your community (i.e. if you [installed IIAB software](https://wiki.iiab.io/go/FAQ#Is_a_quick_installation_possible%3F)).  You'll want to get to know the `sudo iiab-hotspot-off` and `sudo iiab-hotspot-on` commands in the [common customizations](#common-customizations) section below.

<!--CONTEXT: The above layout is by far the most popular — especially with Raspberry Pi's and refurbished laptops — also for example with Intel NUC Mini PC's containing Wi-Fi hardware capable of supporting 12 WiFi client [student] devices.

<!--Optionally a few [common customizations](#common-customizations) are possible, in which case you may want to get to know the `sudo iiab-hotspot-off` and `sudo iiab-hotspot-on` commands.
-->

<u>If however your IIAB device does not contain Wi-Fi hardware capable of AP mode,</u> please read about the [three network modes](#three-network-modes) below.  You'll want to get to know the [`sudo iiab-network`](https://github.com/iiab/iiab/tree/master/roles/network#readme) command (to finalize your networking configuration) as well as learning about common customizations:

<!-- 🍒 GURU TIP 🍒

You might also want to [attach an external Wi-Fi Access Point or Ethernet Router](#optionally-attach-a-wi-fi-access-point-or-ethernet-router-lan-side) to your IIAB, e.g. to expand the number of Wi-Fi client [student] devices.  CAVEAT: Field/Operations communities generally dislike such spaghetti wiring/power/installation/configuration/maintenance complexities as compared to [KISS](https://en.wikipedia.org/wiki/KISS_principle) (e.g. underpaid teachers especially, who strongly prefer All-in-One self-contained Internet-in-a-Box devices, that are battle-tested!)
-->
* [Three Network Modes](#three-network-modes)
  + [Know Your Topology (and IP Addresses)](#know-your-topology-and-ip-addresses)
  + [How is the Bridge (br0) Created?](#how-is-the-bridge-br0-created)
  + [Bluetooth](#bluetooth)
* [NetworkManager](#networkmanager)<br>
* [Common Customizations](#common-customizations)<br>
 &nbsp;&nbsp; [1. Wi-Fi Country Code](#1-wi-fi-country-code)<br>
 &nbsp;&nbsp; [2. AP+STA Mode](#2-apsta-mode)<br>
 &nbsp;&nbsp; [3. Exclude an Interface from br0](#3-exclude-an-interface-from-br0)<br>
 &nbsp;&nbsp; [4. Raspberry Pi Wi-Fi Firmware](#4-raspberry-pi-wi-fi-firmware)<br>
 &nbsp;&nbsp; [5. Static IP Address](#5-static-ip-address)<br>
 &nbsp;&nbsp; [6. Common Network Variables](#6-common-network-variables)<br>
 &nbsp;&nbsp; [7. Other Network Variables](#7-other-network-variables)<br>
 &nbsp;&nbsp; [8. Can I Opt Out of Networking?](#8-can-i-opt-out-of-networking)<br>
 &nbsp;&nbsp; [9. Optionally, Attach a Wi-Fi Access Point or Ethernet Router (LAN Side)](#9-optionally-attach-a-wi-fi-access-point-or-ethernet-router-lan-side)<br>
 &nbsp;&nbsp; [10. External Antenna](#10-external-antenna)<br>
 &nbsp;&nbsp; [11. Netplan](#11-netplan)
* [DNS](#dns)
* [List of Ports / Services](#list-of-ports--services)
  + [Firewall (iptables)](#firewall-iptables)

## Three Network Modes

IIAB supports [three possible network modes](https://github.com/iiab/iiab/wiki/IIAB-Installation#supported-network-modes):

* **Appliance** - your IIAB server acts as any other computer on an already existing network, but exposes its IIAB content and apps/services to this network.  Your IIAB can have a single network interface (we refer to this as the **WAN**).<!-- whether or not it can reach the Internet).-->  This is the interface that you used to install IIAB. 
* **LAN Controller** - allows for creating a local area network, using [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html).  Your IIAB can have a single network interface (we refer to this as the **LAN**) once IIAB is fully installed and internet access in no longer required.
* **Gateway** - allows for creating a local area network, using [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html), optionally caching content using a web-caching proxy (e.g. [Squid](https://github.com/iiab/iiab/blob/master/roles/network/templates/squid/squid.conf.j2))<!--and traffic shaping.-->.  Your IIAB must have two or more network interfaces (**WAN side** and **LAN side**).

<!--🍒 GURU TIPS 🍒

1. IIAB's installer (or the [sudo iiab-network](https://github.com/iiab/iiab/tree/master/roles/network#readme) command) first seeks out the WAN interface, as required for _Appliance_ mode.

2. Then, if it finds other network interfaces (for the LAN), it sets your IIAB to _Gateway_ mode.  NOTE: If "student" client machines (on the LAN side) should have "passthrough" access to Internet (on the WAN side), you also need to set `iiab_gateway_enabled: True` a priori, within [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)

3. Finally, to use _LAN Controller_ mode, you need to make some adjustments, so that all available [network interfaces](https://github.com/iiab/iiab/wiki/IIAB-Platforms#network-adapters) live under the LAN side "bridge" a.k.a. `br0` (e.g. August 2022 tips at [#3330](https://github.com/iiab/iiab/issues/3330#issuecomment-1206793172), for Ubuntu especially).  See also [common customizations (5) and (7)](#common-customizations).
   - **DOES SIDE DOC https://github.com/iiab/iiab/wiki/IIAB-Platforms#network-adapters NEED OVERHAUL?** 
-->

### Know Your Topology (and IP Addresses)

IIAB's **WAN side** IP address is normally assigned by whatever DHCP device manages your building's network (though it's possible to [set a fixed IP address](https://wiki.iiab.io/go/FAQ#How_do_I_set_a_static_IP_address%3F)).  Of course there is no WAN side (and WAN side IP address) if your IIAB is set up in _LAN Controller_ mode!

IIAB's **LAN side** (regardless whether in _Gateway_ or _LAN Controller_ mode) uses a [bridge (br0)](https://en.wikipedia.org/wiki/Network_bridge) to provide a constant virtual interface for local network services. This interface serves dnsmasq for DHCP/DNS and an mDNS daemon (Avahi) for zero-configuration host resolution, decoupling services from physical interface names (e.g., wlan0, eth1, enx0c37961e7ce1) used by client devices and allow "student" devices (that connect to the [LAN side](#three-network-modes) of IIAB) to function as DHCP clients for IP/routing/DNS purposes.

Remember, as some are confused by this, that IIAB's LAN side always has IP address `10.10.10.10` (also known as `box.lan`, or simply `box`).  This IP address is not visible on the [WAN side](#three-network-modes) &mdash; it's only visible on the [LAN side](#three-network-modes).  This IP address is used by all of the bridge's interfaces (whether wireless or wired) and is often useful when testing browsers. Connected clients can access this interface via:

- Multicast DNS (mDNS): [http://box.local](http://box.local) (resolved peer-to-peer via Avahi/Bonjour)
- Unicast DNS / Search Domain: [http://box.lan](http://box.lan) or http://box (resolved via dnsmasq on 10.10.10.10)
- Direct IP: [http://10.10.10.10](http://10.10.10.10)

<!-- 🍒 GURU TIP 🍒 

IIAB uses a bridge br0 ([br0](https://unix.stackexchange.com/questions/458649/what-is-and-what-creates-br0-interface)) to provide a constant virtual interface for dnsmasq's DHCP server that requires a static IP address without knowing network hardware interface names in advance. These hardware interface names were once known as "slaves" (e.g. wlan0, bnet0, eth1, enx0c37961e7ce1) and allow "student" devices (that connect to the [LAN side](#three-network-modes) of IIAB) to function as DHCP clients for IP/routing/DNS purposes. -->

<!--See [How is the Bridge (br0) Created](https://github.com/iiab/iiab/wiki/IIAB-Networking#how-is-the-bridge-br0-created) to learn more.-->

### How is the Bridge (br0) Created?

IIAB's [LAN side](#three-network-modes) bridge ([br0](https://unix.stackexchange.com/questions/458649/what-is-and-what-creates-br0-interface)) is created and configured in one of 3 ways:

1. Until October 2023, Raspberry Pi OS used [dhcpcd](https://roy.marples.name/projects/dhcpcd/) to create `br0`.  See [rpi_debian.yml](https://github.com/iiab/iiab/blob/master/roles/network/tasks/rpi_debian.yml) and related [templates](https://github.com/iiab/iiab/tree/master/roles/network/templates/network).
2. On many OS's (with [systemd-networkd](https://www.freedesktop.org/software/systemd/man/systemd-networkd.service.html)) [systemd](https://en.wikipedia.org/wiki/Systemd) creates `br0`.  See [sysd-netd-debian.yml](https://github.com/iiab/iiab/blob/master/roles/network/tasks/sysd-netd-debian.yml) and related [templates](https://github.com/iiab/iiab/tree/master/roles/network/templates/network).
3. On OS's with [NetworkManager](https://en.wikipedia.org/wiki/NetworkManager) (e.g. Raspberry Pi OS Bookworm, released 2023-10-11) `br0` is in fact created by systemd.  See [NM-debian.yml](https://github.com/iiab/iiab/blob/master/roles/network/tasks/NM-debian.yml) and related [templates](https://github.com/iiab/iiab/tree/master/roles/network/templates/network).

### Bluetooth

[ This can be made to work, but is not mainline as of April 2023. ]

## NetworkManager

Raspberry Pi OS adopted [NetworkManager](https://en.wikipedia.org/wiki/NetworkManager) ([technical docs](https://networkmanager.dev/)) as its new default (moving away from dhcpcd) on [2023-10-11](https://www.raspberrypi.com/news/bookworm-the-new-version-of-raspberry-pi-os/).

As this is further refined in 2023/2024, please see [How is the Bridge (br0) Created?](#how-is-the-bridge-br0-created), [Netplan](#10-netplan) and [DNS](#dns) — while reviewing ongoing progress for Raspberry Pi OS at [#3657](https://github.com/iiab/iiab/issues/3657), [PR #3658](https://github.com/iiab/iiab/pull/3658) and [PR #3659](https://github.com/iiab/iiab/pull/3659).

## Common Customizations

### 1. Wi-Fi Country Code

<!-- 1. <a name="wi-fi-country-code"></a> -->
IIAB tries to set the legally-mandated Wi-Fi country code (regulatory domain) automatically, based on your OS settings, if your IIAB has an internal Wi-Fi hotspot.

You can also change the Wi-Fi country code after IIAB's installed, if necessary.  To do this:
   1. Set `host_country_code: XX` in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) (where `XX` is your actual country code / regulatory domain).
   2. Run `sudo iiab-network` — FYI if `wifi_up_down: True` is set (to attempt [AP+STA mode](#2-apsta-mode), as briefly explained around [Line 94](https://github.com/iiab/iiab/blob/ccc074ee73759d5f7c810648b75cc6ed75dac7ae/vars/local_vars_small.yml#L94-L95) of /etc/iiab/local_vars.yml)) then your IIAB will also attempt to generate a new unique BSSID/MAC address, for internal Wi-Fi interface `ap0` (or `wld0` on Ubuntu 26.04 on Raspberry Pi).  The newly synthesized MAC address will always start with "02".
      - FYI if `wifi_up_down: True`, then IIAB always uses `ap0`or `wld0` as the name of the downstream Wi-Fi interface (when cloning the hardware Wi-Fi interface name, that's used to connect to Wi-Fi upstream).
      - FYI if `wifi_up_down: False`, then the name of your IIAB's Wi-Fi interface will typically be `wlan0` (or whatever's established by the OS).
   3. WARNING: OS settings may [supersede your `host_country_code` setting](https://github.com/iiab/iiab/pull/3537#issuecomment-1513919258) in some circumstances — see [PR #3537](https://github.com/iiab/iiab/pull/3537#issuecomment-1513919258) for more detail.

🍒 GURU TIPS 🍒

- Run `iw reg get` to see the detected Wi-Fi country code and its legal frequencies.
- Run `regdbdump /usr/lib/crda/regulatory.bin` to see the RF (radio frequency) bands associated with each country code (about 1200 lines in total).

### 2. AP+STA Mode

In addition to IIAB's learning hotspot, you can _simultaneously_ connect your IIAB to the Internet &mdash; using the very same Wi-Fi hardware inside your IIAB &mdash; if it supports [AP+STA mode](https://docs.raspap.com/ap-sta/).  WARNING: [Not all Wi-Fi firmware supports this](https://wiki.iiab.io/go/FAQ#Can_I_create_a_Wi-Fi_hotspot_using_an_old_laptop%3F), and even if it does work, bandwidth/stability may suffer!

If for example your IIAB is a Raspberry Pi (and `wifi_up_down: True` was set and enacted, as briefly explained around [Line 94](https://github.com/iiab/iiab/blob/ccc074ee73759d5f7c810648b75cc6ed75dac7ae/vars/local_vars_small.yml#L94-L95) of /etc/iiab/local_vars.yml) you can try these 3 commands at the Linux command-line:

   1. After IIAB's software is fully installed, run [`sudo iiab-hotspot-off`](https://github.com/iiab/iiab/blob/master/roles/network/templates/hostapd/iiab-hotspot-off)
   2. Connect your IIAB to the building's Wi-Fi Internet &mdash; e.g. by running `sudo raspi-config` on Raspberry Pi OS, to enter the building's 2.4 GHz SSID and its password (do not use 5.0 GHz!)  Or do the same thing using IIAB's **Admin Console** (box.lan/admin) **> Control > Wifi Control**.  Or if you must, use the graphical widget in the top-right of your Linux OS's desktop.
   3. Run [`sudo iiab-hotspot-on`](https://github.com/iiab/iiab/blob/master/roles/network/templates/hostapd/iiab-hotspot-on) then Reboot, to verify that "student" Wi-Fi devices can once again connect to your IIAB!  _Note: "student" Wi-Fi devices (i.e. your IIAB's Wi-Fi client devices) are blocked from accessing the Internet [by default](https://github.com/iiab/iiab/blob/0dc7aeed33f082f419a11d92f3bf89ba60401b12/vars/local_vars_small.yml#L95-L97)._

🍒 GURU TIPS 🍒

- Your IIAB cannot set up the downstream Wi-Fi interface (i.e. `ap0` or `wld0`, the machine's internal hotspot) until you've associated your IIAB's upstream Wi-Fi interface (e.g. `wlan0` or similar) with a WiFi Access Point.
- `ap0` must use the same frequency and channel as the upstream Wi-Fi.  Run `iw dev` or `iw wlan0 info` or `iw ap0 info` to see that frequency and channel.
- Your IIAB will synthesize a MAC address for network interface `ap0` — see also the [Wi-Fi Country Code](#1-wi-fi-country-code) section just above.
- For more detail, see [Can IIAB also connect to a school's Wi-Fi internet?](https://wiki.iiab.io/go/FAQ#Can_IIAB_also_connect_to_a_school's_Wi-Fi_internet%3F), [PR #3549](https://github.com/iiab/iiab/pull/3549), [PR #3555](https://github.com/iiab/iiab/pull/3555), [PR #4078](https://github.com/iiab/iiab/pull/4078) and [PR iiab-admin-console#551](https://github.com/iiab/iiab-admin-console/pull/551).

### 3. Exclude an Interface from br0

If your Internet-in-a-Box (IIAB) contains multiple Wi-Fi interfaces, put the following into [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) to ask IIAB not to create a [LAN side](#three-network-modes) access point on the (for example) `wlan0` interface:

   ```
   reserved_device: wlan0
   ```

   This is used to exclude the listed device during network detection, and for calculation of `br0`'s (i.e. LAN side) member/slave devices.  See also: [#2610](https://github.com/iiab/iiab/issues/2610#issuecomment-781888138), PR [#2682](https://github.com/iiab/iiab/pull/2682), PR [#3334](https://github.com/iiab/iiab/pull/3334).

   CONTEXT: IIAB code defaults to the highest numbered when setting up a Wi-Fi hotspot, e.g. IIAB would normally use wlan1 anyway, if it found both {wlan0, wlan1}.  So in this case `reserved_device: wlan0` just avoids ambiguity, explicitly confirming that wlan0 should remain unused by IIAB.
You'd typically do this to force wlan0 onto the [WAN side](#three-network-modes) (e.g. for possible Internet access, or other purposes) of your IIAB.  Guaranteeing that your wlan1 becomes the "learning hotspot" Wi-Fi access point on the LAN side &mdash; i.e. under the bridge (`br0`) &mdash; as shown by running `bridge -d link`.  Background at: [#531](https://github.com/iiab/iiab/pull/531#issuecomment-344963643)

### 4. Raspberry Pi Wi-Fi Firmware

IIAB provides you [WiFi firmware alternatives](https://github.com/iiab/iiab/blob/25d8d6a0c8357624829d391d6dc19fcaf913fe20/vars/local_vars_small.yml#L75-L92) for most Raspberry Pi's, which can allow you to expand the number of Wi-Fi client (student) devices.  If you change this in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) after installing IIAB, you also need to run `cd /opt/iiab/iiab` then `sudo ./runrole --reinstall firmware`

### 5. Static IP Address

If you want to hard-code a Fixed IP Address on the [WAN side](#three-network-modes) of your IIAB, see ["How do I set a static IP address?"](https://wiki.iiab.io/go/FAQ#How_do_I_set_a_static_IP_address%3F) at [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ)

### 6. Common Network Variables

These 2 lines are important defaults in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) originating from mid-2017:
   * `ports_externally_visible: 3` &nbsp; &nbsp; &nbsp; (read [below](#firewall-iptables) to modify your firewall settings for different kinds of campuses/SOHO/families)
   * `iiab_gateway_enabled: False` &nbsp; &nbsp; &nbsp; (blocks [LAN side](#three-network-modes) users from reaching the Internet, while permitting them access to IIAB/local content)

   April 2021 FYI: With iptables v1.8.5+ ([nftables](https://en.wikipedia.org/wiki/Nftables)) evolving, [PR #2728](https://github.com/iiab/iiab/pull/2728) introduced several improvements.  For example, two commands now allow you to quickly enable or disable Internet for student/client devices: (IIAB's gateway behavior)
   * [`sudo iiab-internet-on`](https://github.com/iiab/iiab/blob/master/roles/network/templates/gateway/iiab-internet-on)
   * [`sudo iiab-internet-off`](https://github.com/iiab/iiab/blob/master/roles/network/templates/gateway/iiab-internet-off)

   WARNING: The change will persist (as part of iptables' firewall rule set) through IIAB reboots until (1) the opposite command is run, or until (2) an Ansible command like `sudo iiab-network` is run, using the `iiab-gateway-enabled` variable's value.
RECAP: If you want this changed more permanently (so Ansible doesn't wipe out your setting) change variable `iiab-gateway-enabled` in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) and then run: `sudo iiab-network`

### 7. Other Network Variables

Please see Jerry Vonau's 2021-07-21 summary of [7 networking topology variables](https://github.com/iiab/iiab/issues/815#issuecomment-884497515), that you can set in: [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
<!-- If `./iiab-install` has already completed,  To (re)configure networking after IIAB is installed, run:
```
sudo iiab-network
```
Or if necessary:
```
cd /opt/iiab/iiab
sudo ./runrole --reinstall network
```
-->

### 8. Can I Opt Out of Networking?

Sometimes when installing IIAB on a VM (Virtual Machine) or VPS (Virtual Private Server), you might prefer to avoid running [IIAB's network role](https://github.com/iiab/iiab/tree/master/roles/network#readme).

<!-- Attempts to install outside the usual basic network layout, where one would have to resort to [commenting out the network role](https://github.com/iiab/iiab/blob/0dc7aeed33f082f419a11d92f3bf89ba60401b12/iiab-stages.yml#L63-L65) or [#3004](https://github.com/iiab/iiab/pull/3004) prior to [#3302](https://github.com/iiab/iiab/pull/3302). -->

One way to do this is to add `network_enabled: False` to [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) to skip the network configuration step, while still installing all the prerequisites should you later need to run: [`sudo iiab-network`](https://github.com/iiab/iiab/tree/master/roles/network#readme)

One can also skip installing these prerequisites entirely, by adding `network_install: False` to [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)

(Either way, remember that it's _ALWAYS_ a good idea to customize /etc/iiab/local_vars.yml _PRIOR_ to installing IIAB!)  <!-- **_before you begin installing IIAB or stop the install to edit local_vars.yml when asked if you want to edit local_vars.yml_**. -->

<!-- In either case, there is just enough of the network role remaining to record what is detected, but no network configuration takes place. -->

### 9. Optionally, Attach a Wi-Fi Access Point or Ethernet Router (LAN Side)

Schools tell us they are very unhappy with the Wi-Fi limit built into many Intel NUC Mini PC's, that prevents 12+ simultaneous Wi-Fi client [student] devices from connecting.  So what options do they have?

Attaching external Wi-Fi Access Points, Routers or Switches using an Ethernet cable is one way to expand this number &mdash; e.g. in a community library where a large number of laptops, tablets and/or smartphones are in use.  The Access Points, Routers or Switches will become part of the [LAN side](#three-network-modes) bridge (br0) of your IIAB.

In Most Cases: It's best to disable the DHCP service within your Wi-Fi Access Point or Wi-Fi Router, instead allowing IIAB's own DHCP service ([dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html)) to assign [10.x.x.x IP addresses](https://en.wikipedia.org/wiki/Private_network#Private_IPv4_addresses) to each Wi-Fi client [student] device. Do this within your Wi-Fi device's own control panel (read the manufacturer's instructions if necessary!)

In Other Cases: Some choose to leave the Wi-Fi device's DHCP service enabled.  If so, just be careful to think through carefully whether (1) your IIAB will assign a DHCP IP address to your Wi-Fi device (recommended!) or (2) the other way around, i.e. your Wi-Fi device will assign a DHCP IP address to your IIAB (not recommended or supported!)

FINALLY: Before running [`sudo iiab-network`](https://github.com/iiab/iiab/tree/master/roles/network#readme) to finalize your network configuration, you need to connect your Wi-Fi Access Point(s), Wi-Fi Router(s) and/or Switches to your IIAB, per the final "in-field" layout, and ensure they're all turned on!  EXAMPLE: If you're going to use a wired Ethernet on the [LAN side](#three-network-modes) (i.e. as a "slave" interface within bridge `br0`, for wired and/or wireless client [student] devices) connect all cables and turn everything on, before running `sudo iiab-network`.  ADDITIONAL WARNING: if your wired Ethernet LAN is not connected during boot, you may experience a 2-minute delay similar to [PR #1634](https://github.com/iiab/iiab/pull/1634).  <!-- after IIAB software is installed. --> 

🍒 GURU TIPS 🍒

- Many Raspberry Pi's support up to 32 simultaneous Wi-Fi client [student] devices (IIAB provides you [WiFi firmware alternatives](https://github.com/iiab/iiab/blob/25d8d6a0c8357624829d391d6dc19fcaf913fe20/vars/local_vars_small.yml#L75-L92); if you change this after installing IIAB, you also need to run `cd /opt/iiab/iiab` then `sudo ./runrole firmware`).

- IIAB intentionally does not support attaching Wi-Fi Access Points or Ethernet Routers to Raspberry Pi OS.  The reason is that field implementers prefer hassle-free Internet using ad hoc Ethernet cables (e.g. from the Raspberry Pi IIAB to any nearby/live cablemodem).  If you must attach a Wi-Fi device to your Raspberry Pi IIAB using an Ethernet cable, consider installing [64-bit Ubuntu Server](https://ubuntu.com/download/raspberry-pi) instead of Raspberry Pi OS from the beginning, _before you [install IIAB](https://download.iiab.io)._

- If you're expanding your IIAB's [LAN side](#three-network-modes) via an Ethernet cable with Netplan in the mix (e.g. any recent version of Ubuntu), then see also: [PR #1634](https://github.com/iiab/iiab/pull/1634), [PR #2380](https://github.com/iiab/iiab/pull/2380), [PR #3319](https://github.com/iiab/iiab/pull/3319), [#3330](https://github.com/iiab/iiab/issues/3330), **[#3385 (comment)](https://github.com/iiab/iiab/issues/3385#issuecomment-1263791330)**

### 10. External Antenna

Here is an August 2025 example, that should be helpful to many others: [#4055](https://github.com/iiab/iiab/issues/4055)

The most important lesson being to set `wifi_up_down: false` in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) when using a USB antenna, like the Panda Wireless PAU09 N600.

### 11. Netplan

[Netplan](https://netplan.io) allows pre-configuring of network interfaces during Ubuntu installation &mdash; and every subsequent boot.  (Netplan was originally designed for the cloud, was mainlined by Ubuntu 18.04 in 2018, and made authoritative starting with Ubuntu 20.04 in 2020.  Netplan should generally work with Linux Mint too.)

- Supports [systemd-networkd](https://manpages.ubuntu.com/manpages/jammy/man5/systemd.network.5.html)<!-- https://www.freedesktop.org/software/systemd/man/systemd-networkd.service.html --> and/or [NetworkManager](https://en.wikipedia.org/wiki/NetworkManager)<!-- https://help.ubuntu.com/community/NetworkManager -->.
- Please see IIAB's `/etc/netplan` examples within [IIAB Platforms > Operating Systems](https://github.com/iiab/iiab/wiki/IIAB-Platforms#ubuntu-2204).
  - During every boot (or running of `sudo netplan apply`), `/etc/netplan/*.yaml` files take precedence over pre-existing networking files (e.g. specifying what will end up in /run/systemd/network).
  - If you're expanding your IIAB's [LAN side](#three-network-modes) via an Ethernet cable with Netplan in the mix, see also: [PR #1634](https://github.com/iiab/iiab/pull/1634), [#2379 (comment)](https://github.com/iiab/iiab/issues/2379#issuecomment-630512598), [PR #2380](https://github.com/iiab/iiab/pull/2380), [PR #3319](https://github.com/iiab/iiab/pull/3319), [#3330](https://github.com/iiab/iiab/issues/3330), **[#3385 (comment)](https://github.com/iiab/iiab/issues/3385#issuecomment-1263791330)**, [PR #3537](https://github.com/iiab/iiab/pull/3537)
    - NOTE: [br0](#how-is-the-bridge-br0-created) (i.e. IIAB's LAN-side bridge) doesn't get defined in `/etc/netplan`, but the underlying systemd files are still used ([PR #3537](https://github.com/iiab/iiab/pull/3537#issuecomment-1514791824)).
- You can learn a lot from [Ubuntu's Network Configuration](https://ubuntu.com/server/docs/network-configuration) doc, by looking over their [Netplan examples](https://netplan.io/examples), and reading their [Netplan FAQ](https://netplan.io/faq).
  - Netplan is [officially coming](https://discourse.ubuntu.com/t/ubuntu-desktop-charting-a-course-for-the-future/38092) to Ubuntu Desktop 23.10+ — see "The future of Netplan desktop integration" within 2023-07-18's ["A declarative approach to Linux networking with Netplan"](https://ubuntu.com/blog/a-declarative-approach-to-linux-networking-with-netplan).
  - Ubuntu Desktop 23.10 [FYI](https://discourse.ubuntu.com/t/mantic-minotaur-release-notes/35534): "The configuration file /etc/netplan/01-network-manager-all.yaml (which specifies Network Manager as the netplan renderer) has been moved to `/lib/netplan/00-network-manager-all.yaml` to reflect the fact that it should not be edited."

## DNS

DNS (name resolution) for [LAN side](#three-network-modes) clients is provided by [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html).  <!-- service, unless you override that in favor of named (BIND) in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)-->

However some Linux distributions do not function well with dnsmasq's default service (several of these ship with systemd unit files that have a timing problem).  As a result, IIAB instead uses its own [iiab-dnsmasq](https://github.com/iiab/iiab/blob/d082e8136239851bfc711b28b43a37cadd86af2f/roles/network/tasks/enable_services.yml#L1-L65) service &mdash; to start dnsmasq at the correct time during boot and IIAB disables the OS's stock dnsmasq unit file across all distros, to be safe. Finally, *after* your IIAB install is complete, you can monitor dnsmasq as follows:
    systemctl status dnsmasq

🍒 GURU TIPS 🍒

IN [APPLIANCE MODE](https://github.com/iiab/iiab/wiki/IIAB-Networking#three-network-modes):

 &nbsp; &nbsp; (1a) [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html) provides a caching name server, just for the IIAB box itself (on Raspberry Pi OS only).

 &nbsp; &nbsp; (1b) Ubuntu 18.04+ [systemd-resolved](https://www.freedesktop.org/software/systemd/man/systemd-resolved.service.html) runs on 127.0.0.53 providing DNS lookups (as seen in /etc/resolv.conf).

<!--
<strike>dnsmasq is _disabled_ when IIAB is in Appliance mode.  _[No longer true as of mid-2019?]</strike>_
-->

OUTSIDE OF [APPLIANCE MODE](https://github.com/iiab/iiab/wiki/IIAB-Networking#three-network-modes):

 &nbsp; &nbsp; (2a) [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html) provides _both DHCP and DNS server functionality_ for the [LAN side](#three-network-modes) clients.  On Raspberry Pi OS, dnsmasq provides DNS lookups for the box itself.

 &nbsp; &nbsp; (2b) Ubuntu 18.04+ [systemd-resolved](https://www.freedesktop.org/software/systemd/man/systemd-resolved.service.html) runs on 127.0.0.53 providing DNS lookups (as seen in /etc/resolv.conf).  But all LAN side clients use dnsmasq.
<!--
<strike>dnsmasq provides _both DHCP and DNS server functionality_ when IIAB isn't in Appliance mode.</strike>

<strike>3) While LAN side clients use dnsmasq, IIAB boxes use one of the following to get their own DNS from upstream:</strike>

<strike>`systemctl status dhcpcd              # Raspbian`</strike><br>
<strike>`systemctl status systemd-networkd    # Debian 9 Stretch`</strike><br>
<strike>`systemctl status  ? ? ?              # Debian 10 Buster`</strike><br>
<strike>`systemctl status systemd-resolved    # Ubuntu 18.04 (see netplan.io, replacing ifupdown)`</strike>
-->

 &nbsp; &nbsp; (3) On Raspberry Pi OS, note that (a) systemd service [wpa_supplicant](https://en.wikipedia.org/wiki/Wpa_supplicant) [was, up until Raspberry Pi OS Bullseye] started by the [dhcpcd](https://roy.marples.name/projects/dhcpcd/) service [however since Raspberry Pi OS Bookworm was released 2023-10-11, wpa-supplicant appears to instead now be started by NetworkManager] (b) your building's Wi-Fi SSID and password can be put into /etc/wpa_supplicant/wpa_supplicant.conf by running the `sudo raspi-config` command.

## List of Ports / Services

Many of the port numbers below can be changed when installing IIAB.  If you need to do this, look over the default ports in [default_vars.yml](https://github.com/iiab/iiab/blob/master/vars/default_vars.yml), and then override those that are necessary within [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)

|Protocol  | Port                              |Service                                         |
|:--------:|:---------------------------------:|------------------------------------------------|
| TCP      | 22                                | sshd                                           |
| TCP      | 80                                | [nginx (was apache2)](https://github.com/iiab/iiab/tree/master/roles/nginx#readme)                            |
| TCP      | 83, 5060, 5160, 5161, 10000-20000 | pbx (Asterisk & FreePBX)                       |
| UDP      | 137, 138                          | samba                                          |
| TCP      | 139, 445                          | samba                                          |
| TCP      | 631                               | cups (printing)                                |
| TCP      | 873                               | xinetd (xs-rsync, for legacy XOs) [[DEPRECATED]](https://github.com/iiab/iiab/tree/master/roles/0-DEPRECATED-ROLES/idmgr) |
| UDP      | 1194                              | openvpn outgoing and not in iptables           |
| TCP      | 1705                              | openvpn outgoing handle announcements          |        
| TCP      | 1880                              | nodered                                        |
| TCP      | 1883                              | mosquitto                                      |
| TCP      | 3000                              | kiwix-serve                                    |
| TCP      | 3128, 3129                        | squid                                          |
| TCP      | 3130                              | squid / dansguardian [[DEPRECATED]](https://github.com/iiab/iiab/blob/master/roles/network/tasks/dansguardian.yml.unused)              |
| TCP      | 4244                              | internetarchive                                |
| TCP      | 4369, 5222, 5223, 5280, 47893     | ejabberd OR ejabberd-xs [[DEPRECATED]](https://github.com/iiab/iiab/tree/master/roles/0-DEPRECATED-ROLES/ejabberd)           |
| UDP      | 5353                              | avahi, mDNS, bonjour                           |
| UDP      | 5959-5970                         | remoteit (outbound traffic)                    |
| TCP      | 8000                              | jupyterhub                                     |
| TCP      | 8006                              | kalite-serve-fr [DEPRECATED]                   |
| TCP      | 8007                              | kalite-serve-es [DEPRECATED]                   |
| TCP      | 8008                              | kalite-serve (English & others) [DEPRECATED]   |
| TCP      | 8009                              | kolibri                                        |
| TCP      | 8010                              | calibre-serve (if avoiding idmgr/8080)         |
| TCP      | 8080                              | calibre-serve OR idmgr (for legacy XOs)        |
| TCP      | 1935, 8081                        | cham video streaming server (nginx,rtmp) [[PROPOSED]](https://github.com/iiab/iiab/pull/1743) |
| TCP      | 8083                              | calibre-web                                    |
| TCP      | 8089                              | sugarizer                                      |
| TCP      | 8090                              | apache2 (NGINX proxying to legacy svcs) [[DEPRECATED]](https://github.com/iiab/iiab/tree/master/roles/nginx#readme) |
| TCP      | 9090                              | captiveportal                                  |
| TCP      | 9091, 51413                       | transmission (BitTorrent downloader)           |
| TCP      | 10000-10499, 12080 (main), 12443  | azuracast                                      |
| TCP      | 27017 (formerly 27018)            | mongodb (if used by Sugarizer)                 |
| TCP      | 27701                             | anki sync server                               |
| UDP      | 30000                             | minetest (Minecraft, but open source!)         |

### Firewall (iptables)

On the [LAN side](#three-network-modes), all ports except for [databases ports](https://github.com/iiab/iiab/blob/60763fab8e41ee126a21af250cb6639203cbaed3/roles/network/templates/gateway/iiab-gen-iptables#L127-L139) are generally open.

On the [WAN side](#three-network-modes), "campus access" to [10+ common IIAB services](https://github.com/iiab/iiab/blob/60763fab8e41ee126a21af250cb6639203cbaed3/roles/network/templates/gateway/iiab-gen-iptables#L163-L190) like Kiwix (3000), KA Lite (8008) and Calibre (8010 or 8080) is enabled by default.  Override this default by uncommenting **just one** of the following lines in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F):

    #ports_externally_visible: 0 # none
    #ports_externally_visible: 1 # ssh only
    #ports_externally_visible: 2 # ssh + http-or-https (for Admin Console's box.lan/admin too)
    ports_externally_visible: 3  # ssh + http-or-https + common IIAB services  <--  DEFAULT
    #ports_externally_visible: 4 # ssh + http-or-https + common IIAB services + Samba
    #ports_externally_visible: 5 # all but databases

If your IIAB is already installed, run [sudo iiab-network](https://github.com/iiab/iiab/blob/master/iiab-network) to put this firewall change into effect.

If necessary, you can further customize your iptables firewall by modifying [/opt/iiab/iiab/roles/network/templates/gateway/iiab-gen-iptables](https://github.com/iiab/iiab/blob/master/roles/network/templates/gateway/iiab-gen-iptables) (part of Ansible's [network](https://github.com/iiab/iiab/tree/master/roles/network#readme) role, this is the template for the `/usr/bin/iiab-gen-iptables` command).  As above, you'd then need to run `sudo iiab-network` to put your firewall changes into effect.

To see your current firewall rules, run `iptables-save` (which is more reliable than looking at `/etc/iptables/rules.v4`).  Use commands like `iptables -L -n` &mdash; also running `iptables -L -v -t nat` and `lsmod` can be useful, e.g. if verifying that 'MASQUERADING' is on (for IIAB's gateway behavior, summarized further above).

And if you really want to get rid of all iptables firewall rules, running `iptables -F` is the most important of [3 commands](https://github.com/iiab/iiab/blob/60763fab8e41ee126a21af250cb6639203cbaed3/roles/network/templates/gateway/iiab-gen-iptables#L115-L118).

**_Please also read ["Any other networking tips?"](https://wiki.iiab.io/go/FAQ#Any_other_networking_tips%3F) within [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ)_**

<!--
## DOC REFINEMENT IDEAS: (JV/AH 2022-10-24 DRAFT)
- Simplify high-level explanations
  - Scope & audience
  - Paint the landscape, as simply as possible
## DOC REFINEMENT IDEAS: (JV/AH 2022-10-24 DRAFT)
  - Outline [NetworkManager](https://en.wikipedia.org/wiki/NetworkManager), [systemd](https://en.wikipedia.org/wiki/Systemd), [netplan](https://netplan.io) configuration tips from https://github.com/iiab/iiab/wiki/IIAB-Platforms &mdash; which other [key concepts](https://ubuntu.com/server/docs/network-configuration) ?
  - For the ["Common Customizations"](#common-customizations) section especially?
  - Mention past/future trends on Raspberry Pi & mainline OS's
- Contextualize or mention associated mini-docs like:
  - https://github.com/iiab/iiab/tree/master/roles/network#readme
  - FAQ.IIAB.IO -> [18 How do I provide Wi-Fi (wireless) to all my kids?](https://wiki.iiab.io/go/FAQ#How_do_I_provide_Wi-Fi_(wireless)_to_all_my_kids%3F)
  - FAQ.IIAB.IO -> [19 Can I create a Wi-Fi hotspot using an old laptop?](https://wiki.iiab.io/go/FAQ#Can_I_create_a_Wi-Fi_hotspot_using_an_old_laptop%3F)
  - FAQ.IIAB.IO -> [20 How do I change the wireless network name?](https://wiki.iiab.io/go/FAQ#How_do_I_change_the_wireless_network_name%3F)
  - FAQ.IIAB.IO -> [21 Can I name my server something other than http://BOX.LAN ?](https://wiki.iiab.io/go/FAQ#Can_I_name_my_server_something_other_than_http://BOX.LAN_%3F)
  - FAQ.IIAB.IO -> [22 How do I set a static IP address?](https://wiki.iiab.io/go/FAQ#How_do_I_set_a_static_IP_address%3F)
  - FAQ.IIAB.IO -> [23 Any other networking tips?](https://wiki.iiab.io/go/FAQ#Any_other_networking_tips%3F)
- Delineate advanced (lesser supported) networking options
  - Make 100% clear these are AT YOUR OWN RISK
  - Provide tips to lead people in the right direction
- Delineate UNSUPPORTED options!
-->