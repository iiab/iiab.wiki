# Internet-in-a-Box (IIAB) Networking

## Simple Option: Learning Hotspot Inside

<u>If your Internet-in-a-Box (IIAB) device contains Wi-Fi hardware capable of AP mode</u> ([Access Point mode](https://wiki.iiab.io/go/FAQ#Can_I_create_a_Wi-Fi_hotspot_using_an_old_laptop%3F), e.g. to broadcast to many students) it's likely already working as a [**Learning Hotspot**](https://internet-in-a-box.org/) for your community (i.e. if you [installed IIAB software](https://wiki.iiab.io/go/FAQ#Is_a_quick_installation_possible%3F)).  You'll want to get to know the `sudo iiab-hotspot-off` and `sudo iiab-hotspot-on` commands in the [common customizations](#common-customizations) section below.

<u>If however your IIAB device does not contain Wi-Fi hardware capable of AP mode,</u> please read about the [three network modes](#three-network-modes) below.  You'll want to get to know the [`sudo iiab-network`](https://github.com/iiab/iiab/tree/master/roles/network#readme) command (to finalize your networking configuration) as well as learning about common customizations:

- [Three Network Modes](#three-network-modes)
  - [Can Client Devices Reach the Internet?](#can-client-devices-reach-the-internet)
  - [Know Your Topology (and IP Addresses)](#know-your-topology-and-ip-addresses)
  - [Check Your Network](#check-your-network)
  - [How is the Bridge (br0) Created?](#how-is-the-bridge-br0-created)
  - [Bluetooth](#bluetooth)
- [NetworkManager](#networkmanager)
- [Common Customizations](#common-customizations)
  - [1. Wi-Fi Country Code](#1-wi-fi-country-code)
  - [2. AP+STA Mode](#2-apsta-mode)
  - [3. Exclude an Interface from br0](#3-exclude-an-interface-from-br0)
  - [4. Raspberry Pi Wi-Fi Firmware](#4-raspberry-pi-wi-fi-firmware)
  - [5. Static IP Address](#5-static-ip-address)
  - [6. Common Network Variables](#6-common-network-variables)
  - [7. Other Network Variables](#7-other-network-variables)
  - [8. Can I Opt Out of Networking?](#8-can-i-opt-out-of-networking)
  - [9. Optionally, Attach a Wi-Fi Access Point or Ethernet Router (LAN Side)](#9-optionally-attach-a-wi-fi-access-point-or-ethernet-router-lan-side)
  - [10. External Antenna](#10-external-antenna)
  - [11. Netplan](#11-netplan)
- [DNS](#dns)
- [List of Ports / Services](#list-of-ports--services)
- [Firewall (ufw)](#firewall-iptables)
  - [Choose Which Ports Are Open](#choose-which-ports-are-open)
  - [Add Your Own Firewall Rules](#add-your-own-firewall-rules)
  - [Inspect the Firewall](#inspect-the-firewall)
  - [If Your Internet Connection Changes](#if-your-internet-connection-changes)
  - [Turn the Firewall Off](#turn-the-firewall-off)
  - [Upgrade an Older IIAB to ufw](#upgrade-an-older-iiab-to-ufw)

## Three Network Modes

IIAB has two sides: the **WAN side** (your building's network, and often the Internet) and the **LAN side** (IIAB's own network, for student devices).  Which sides are in use determines its network mode:

| Mode | WAN side | LAN side | What it does |
|:-----|:--------:|:--------:|:-------------|
| **Appliance** | Yes | No | IIAB acts as any other computer on an existing network, and offers its content and apps to that network. |
| **LAN Controller** | No | Yes | IIAB creates its own local network, with no Internet connection. |
| **Gateway** | Yes | Yes | IIAB creates its own local network, and is also connected to another network.  Needs two or more network interfaces.  (With [AP+STA mode](#2-apsta-mode), one Wi-Fi adapter can serve as two.) |

`sudo iiab-network` detects your network interfaces, and chooses the mode.  You can also choose one in IIAB's **Admin Console** (http://box.lan/admin) under **Configure > Network Parameters**.

### Can Client Devices Reach the Internet?

Not by default, **even in Gateway mode**.  This is set by `iiab_gateway_enabled` in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F), and it applies to devices on the [LAN side](#three-network-modes):

| | `iiab_gateway_enabled: False` (default) | `iiab_gateway_enabled: True` |
|:--|:--|:--|
| **Internet** | Refused | Allowed, over IPv4 |
| **Ordinary DNS** (port 53) | Always answered by IIAB, even if a device is set to use e.g. 8.8.8.8 | Devices can use any DNS server, unless you set `block_DNS: True` |
| **Encrypted DNS** (port 853) | Refused | Allowed, unless you set `block_DNS: True` |
| **HTTPS websites** (port 443) | Refused | Allowed, unless you set `gw_block_https: True` |
| **[Captive Portal](https://wiki.iiab.io/go/FAQ#Captive_Portal_Administration:_What_tips_%26_tricks_exist%3F)** (if `captiveportal_enabled: True`) | Active | Inactive |

To change this quickly:

- [`sudo iiab-internet-on`](https://github.com/iiab/iiab/blob/master/roles/network/templates/gateway/iiab-internet-on.j2)
- [`sudo iiab-internet-off`](https://github.com/iiab/iiab/blob/master/roles/network/templates/gateway/iiab-internet-off.j2)

The change survives reboots, until (1) you run the opposite command, or (2) `sudo iiab-network` is run, which goes back to the value of `iiab_gateway_enabled`.

To change it permanently, set `iiab_gateway_enabled` in /etc/iiab/local_vars.yml, and then run `sudo iiab-network`

### Know Your Topology (and IP Addresses)

IIAB's **WAN side** IP address is normally assigned by whatever DHCP device manages your building's network (though it's possible to [set a fixed IP address](https://wiki.iiab.io/go/FAQ#How_do_I_set_a_static_IP_address%3F)).  There is no WAN side IP address in _LAN Controller_ mode.

IIAB's **LAN side** always has IP address `10.10.10.10`, in both _Gateway_ and _LAN Controller_ modes.  It belongs to a [bridge](https://en.wikipedia.org/wiki/Network_bridge) named `br0`, which joins all of the LAN side's interfaces (wireless and wired) into one network.  So IIAB's services don't need to know the names of the physical interfaces (e.g. `wlan0`, `eth1`, `enx0c37961e7ce1`).

IIAB gives each LAN side device an address from `10.10.10.11` to `10.10.10.254`, using DHCP.  Do not change `lan_ip` to another network: this address range is fixed in [IIAB's dnsmasq configuration](https://github.com/iiab/iiab/blob/master/roles/network/templates/network/dnsmasq.conf.j2).

LAN side devices can reach IIAB using any of these:

- [http://box.lan](http://box.lan) or http://box (DNS, answered by dnsmasq)
- [http://box.local](http://box.local) (mDNS, answered by Avahi &mdash; if the device supports mDNS)
- [http://10.10.10.10](http://10.10.10.10)

`10.10.10.10`, `box.lan` and `box` only work on the LAN side.  From the WAN side, use IIAB's WAN side IP address.

### Check Your Network

Run these on your IIAB:

| Command | What it shows |
|:--------|:--------------|
| `grep iiab_network_mode /etc/iiab/iiab.ini` | Network mode: Appliance, LanController or Gateway |
| `grep DEVICE /etc/iiab/iiab.env` | Names of the LAN side and WAN side interfaces |
| `ip -br addr` | IP address of each interface |
| `bridge -d link` | Interfaces under the bridge (`br0`), i.e. on the LAN side |
| `systemctl status hostapd` | Is the Wi-Fi hotspot running? |
| `systemctl status dnsmasq` | Is DHCP and DNS running, for the LAN side? |
| `sudo ufw status verbose` | [Firewall](#firewall-iptables) rules |
| `sudo iiab-diagnostics` | Collects all of the above and much more, for when you ask for help |

Always run `sudo iiab-network` after you add or remove a network adapter, and then reboot.

### How is the Bridge (br0) Created?

`sudo iiab-network` creates `br0` in one of these ways, depending on your OS:

1. **If the OS has an `/etc/netplan` directory** (e.g. Ubuntu and Linux Mint): IIAB writes `/etc/netplan/60-iiab.yaml`, and adds the Wi-Fi hotspot to the bridge using `/etc/netplan/60-WiFi.yaml`.  See [netplan-br0.yml](https://github.com/iiab/iiab/blob/master/roles/network/tasks/netplan-br0.yml) and [Netplan](#11-netplan).
2. **Otherwise, if the OS uses NetworkManager or systemd-networkd**: systemd-networkd creates the bridge, from `/etc/systemd/network/IIAB-Bridge.netdev` and `/etc/systemd/network/IIAB-Bridge.network`.  See [sysd-netd-debian.yml](https://github.com/iiab/iiab/blob/master/roles/network/tasks/sysd-netd-debian.yml) and [NM-debian.yml](https://github.com/iiab/iiab/blob/master/roles/network/tasks/NM-debian.yml).
3. **Legacy**: [rpi_debian.yml](https://github.com/iiab/iiab/blob/master/roles/network/tasks/rpi_debian.yml) is for Raspberry Pi OS without NetworkManager.  That was the default until [October 2023](https://www.raspberrypi.com/news/bookworm-the-new-version-of-raspberry-pi-os/), and IIAB [no longer supports](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems) those versions.

The [templates](https://github.com/iiab/iiab/tree/master/roles/network/templates/network) for all of these are in IIAB's network role.

### Bluetooth

On Raspberry Pi, devices can also connect to IIAB's LAN side over Bluetooth.  This is off by default.

- To turn it on or off, run `sudo iiab-bt-pan-on` or `sudo iiab-bt-pan-off`
- Or use Admin Console: **Control > Bluetooth Control**
- Or set `bluetooth_enabled: True` in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) prior to installing IIAB

For more detail, see the [Bluetooth README](https://github.com/iiab/iiab/tree/master/roles/bluetooth#readme).

## NetworkManager

[NetworkManager](https://en.wikipedia.org/wiki/NetworkManager) ([technical docs](https://networkmanager.dev/)) has been the default on Raspberry Pi OS since [October 2023](https://www.raspberrypi.com/news/bookworm-the-new-version-of-raspberry-pi-os/).  Where it's in use, NetworkManager handles your IIAB's connection to the building's network or Internet (WAN side).  IIAB's hotspot is run by [hostapd](https://en.wikipedia.org/wiki/Hostapd) instead.  In [AP+STA mode](#2-apsta-mode) (the default) IIAB tells NetworkManager to leave the hotspot's interface alone.

To see NetworkManager's connections, run `nmcli device` and `nmcli connection`

See also: [How is the Bridge (br0) Created?](#how-is-the-bridge-br0-created), [Netplan](#11-netplan) and [DNS](#dns)

## Common Customizations

These are set in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F).  Unless noted otherwise, run `sudo iiab-network` after changing them, and then reboot.

### 1. Wi-Fi Country Code

Please set `host_country_code: XX` in /etc/iiab/local_vars.yml, where `XX` is your actual country code (legally-mandated regulatory domain).  The default is `US`.  IIAB uses this for its own Wi-Fi hotspot.

Your OS has its own Wi-Fi country code, for connecting to other Wi-Fi networks.  On Raspberry Pi OS, set it by running `sudo raspi-config`.  If your OS uses systemd-networkd, the 2 country codes must match: if they don't, `sudo iiab-network` shows a red error that explains where to look, and then continues.

🍒 GURU TIPS 🍒

- Run `iw reg get` to see the country code in use, and its legal frequencies.
- Run `grep country_code /etc/iiab/iiab.ini` to see the country code that IIAB found (`host_country_code_found`) and the one it applied to the hotspot (`host_country_code_applied`).

### 2. AP+STA Mode

In addition to IIAB's learning hotspot, you can _simultaneously_ connect your IIAB to the Internet &mdash; using the very same Wi-Fi hardware inside your IIAB &mdash; if it supports [AP+STA mode](https://docs.raspap.com/ap-sta/).  WARNING: [Not all Wi-Fi firmware supports this](https://wiki.iiab.io/go/FAQ#Can_I_create_a_Wi-Fi_hotspot_using_an_old_laptop%3F), and even if it does work, bandwidth/stability may suffer!

This needs `wifi_up_down: True` in /etc/iiab/local_vars.yml, which is the default.  Then:

1. After IIAB's software is fully installed, run [`sudo iiab-hotspot-off`](https://github.com/iiab/iiab/blob/master/roles/network/templates/hostapd/iiab-hotspot-off.j2)
2. Connect your IIAB to the building's **2.4 GHz** Wi-Fi (do not use 5 GHz!)  Use any one of these:
   - Admin Console: **Control > WiFi Control**
   - `sudo raspi-config` on Raspberry Pi OS
   - The Wi-Fi menu of your OS's graphical desktop
3. Run [`sudo iiab-hotspot-on`](https://github.com/iiab/iiab/blob/master/roles/network/templates/hostapd/iiab-hotspot-on.j2) and then reboot.
4. Verify that "student" Wi-Fi devices can once again connect to your IIAB!  These devices [can't reach the Internet](#can-client-devices-reach-the-internet) by default.

🍒 GURU TIPS 🍒

- The hotspot must use the same Wi-Fi channel as the building's Wi-Fi.  That's why 5 GHz is a problem: IIAB's hotspot uses 2.4 GHz by default, and IIAB only copies the building's channel to its hotspot if it's a 2.4 GHz channel (1 to 13).
- Run `iw dev` to see the channel of each Wi-Fi interface.
- The hotspot's interface is named `ap0`, or `wld0` on a Raspberry Pi with Ubuntu 26.04 or later.  If you set `wifi_up_down: False`, the hotspot instead uses the hardware's own interface (typically `wlan0`), and that adapter can no longer connect to the building's Wi-Fi at the same time.
- `sudo iiab-network` generates a new MAC address for `ap0` or `wld0`, which always starts with `02`.
- For more detail, see [Can IIAB also connect to a school's Wi-Fi internet?](https://wiki.iiab.io/go/FAQ#Can_IIAB_also_connect_to_a_school's_Wi-Fi_internet%3F), [PR #3549](https://github.com/iiab/iiab/pull/3549), [PR #3555](https://github.com/iiab/iiab/pull/3555), [PR #4078](https://github.com/iiab/iiab/pull/4078) and [PR iiab-admin-console#551](https://github.com/iiab/iiab-admin-console/pull/551).

### 3. Exclude an Interface from br0

If your IIAB contains multiple Wi-Fi interfaces, you can tell IIAB which one _not_ to use for its hotspot.  For example, put this in /etc/iiab/local_vars.yml:

```
reserved_device: wlan0
```

IIAB then leaves `wlan0` out when it works out which interfaces belong to the [LAN side](#three-network-modes) bridge (`br0`).  You'd typically do this to keep `wlan0` for the [WAN side](#three-network-modes), e.g. for Internet access.

If IIAB finds both `wlan0` and `wlan1`, it uses the last one (`wlan1`) for the hotspot anyway.  So here, `reserved_device: wlan0` just avoids any ambiguity.

To verify, run `bridge -d link`.  See also: [#2610 (comment)](https://github.com/iiab/iiab/issues/2610#issuecomment-781888138), [PR #2682](https://github.com/iiab/iiab/pull/2682), [PR #3334](https://github.com/iiab/iiab/pull/3334).

### 4. Raspberry Pi Wi-Fi Firmware

A Raspberry Pi's standard Wi-Fi firmware limits how many student devices can use its internal hotspot at once.  IIAB can install other firmware to raise that limit.  Choose it in /etc/iiab/local_vars.yml:

| Raspberry Pi | Variable | Main choices |
|:-------------|:---------|:--------|
| 3 B+, 4, 5, 500 | `rpi3bplus_rpi4_wifi_firmware` | `19` devices (default)<br>`24` devices, but without [AP+STA mode](#2-apsta-mode)<br>`os` keeps your OS's firmware |
| Zero W, 3 | `rpizerow_rpi3_wifi_firmware` | `os` keeps your OS's firmware (default)<br>`30` devices |

These variables don't apply to the Raspberry Pi 400 and Zero 2 W, which use other Wi-Fi chips.

If IIAB is already installed, then run:

```
cd /opt/iiab/iiab
sudo ./runrole --reinstall firmware
```

Background: [#823 (comment)](https://github.com/iiab/iiab/issues/823#issuecomment-662285202), [#2853](https://github.com/iiab/iiab/issues/2853)

### 5. Static IP Address

If you want to hard-code a Fixed IP Address on the [WAN side](#three-network-modes) of your IIAB, see ["How do I set a static IP address?"](https://wiki.iiab.io/go/FAQ#How_do_I_set_a_static_IP_address%3F) at [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ)

### 6. Common Network Variables

| Variable | Default | Purpose |
|:---------|:--------|:--------|
| `iiab_gateway_enabled` | `False` | [Can client devices reach the Internet?](#can-client-devices-reach-the-internet) |
| `ports_externally_visible` | `3` | [Which ports are open on the WAN side?](#choose-which-ports-are-open) |
| `host_ssid` | `Internet in a Box` | [Name of the Wi-Fi hotspot](https://wiki.iiab.io/go/FAQ#How_do_I_change_the_Wi-Fi_hotspot_name%3F) |
| `hostapd_secure`<br>`hostapd_password` | `False`<br>`changeme` | [Password-protect the Wi-Fi hotspot](https://wiki.iiab.io/go/FAQ#Can_I_password_protect_the_Wi-Fi_hotspot%3F) |
| `host_country_code` | `US` | [Wi-Fi country code](#1-wi-fi-country-code) |
| `host_channel` | `6` | Wi-Fi channel of the hotspot |
| `wifi_up_down` | `True` | [AP+STA mode](#2-apsta-mode) |
| `hostapd_enabled` | `True` | Turns on the Wi-Fi hotspot, if the hardware supports it |

### 7. Other Network Variables

These override what `sudo iiab-network` would otherwise detect.  Most IIAB's don't need them:

| Variable | Default | Purpose |
|:---------|:--------|:--------|
| `reserved_device` | (not set) | [Keep an interface out of `br0`](#3-exclude-an-interface-from-br0) |
| `use_wired_slaves` | `False` | [Add Ethernet ports to `br0`](#9-optionally-attach-a-wi-fi-access-point-or-ethernet-router-lan-side) |
| `iiab_lan_enabled` | `True` | `False` turns off the LAN side, i.e. _Appliance_ mode |
| `iiab_wan_enabled` | `True` | `False` turns off the WAN side, i.e. _LAN Controller_ mode |
| `user_wan_iface` | `auto` | Name of the WAN side interface |
| `user_lan_iface` | `auto` | Name of the LAN side interface |
| `wan_nameserver` | (not set) | DNS server that dnsmasq sends LAN side devices' lookups to |
| `block_DNS` | `False` | Makes all client devices use IIAB's DNS, even when `iiab_gateway_enabled: True` |
| `gw_block_https` | `False` | Blocks HTTPS websites, even when `iiab_gateway_enabled: True` |
| `squid_install`<br>`squid_enabled` | `False` | Squid caches websites for client devices, in _Gateway_ mode.  It only works with HTTP sites, not HTTPS.  CAUTION: it gives client devices access to HTTP sites, even when `iiab_gateway_enabled: False` |
| `dns_jail_enabled` | `False` | Makes all names resolve to IIAB.  Only enable this after installing IIAB. |

See [default_vars.yml](https://github.com/iiab/iiab/blob/master/vars/default_vars.yml) for more variables, and Jerry Vonau's [2021 summary](https://github.com/iiab/iiab/issues/815#issuecomment-884497515) for background.

### 8. Can I Opt Out of Networking?

Sometimes when installing IIAB on a VM (Virtual Machine) or VPS (Virtual Private Server), you might prefer to avoid running [IIAB's network role](https://github.com/iiab/iiab/tree/master/roles/network#readme).

One way to do this is to add `network_enabled: False` to /etc/iiab/local_vars.yml.  This skips the network configuration step, while still installing all the prerequisites, should you later need to run `sudo iiab-network`

You can also skip installing these prerequisites entirely, by adding `network_install: False` to /etc/iiab/local_vars.yml

Either way, IIAB does **not** set up a [firewall](#firewall-iptables), so please set up your own!

(And remember that it's _ALWAYS_ a good idea to customize /etc/iiab/local_vars.yml _PRIOR_ to installing IIAB!)

### 9. Optionally, Attach a Wi-Fi Access Point or Ethernet Router (LAN Side)

Schools tell us they are very unhappy with the Wi-Fi limit built into many Intel NUC Mini PC's, that prevents 12+ simultaneous Wi-Fi client [student] devices from connecting.  Attaching an external Wi-Fi Access Point, Router or Switch using an Ethernet cable is one way to expand this number.  It becomes part of the [LAN side](#three-network-modes) bridge (`br0`) of your IIAB.

**IIAB does not add Ethernet ports to its LAN side by default**, so that an Ethernet cable can bring Internet to your IIAB.  To change this:

1. Add this to /etc/iiab/local_vars.yml:

   ```
   use_wired_slaves: True
   ```

2. In your Access Point or Router's own control panel, turn off its DHCP service.  IIAB will then assign an IP address to each student device.
3. Connect all cables according to your final "in-field" layout, and turn everything on.
4. Run `sudo iiab-network` and then reboot.
5. Run `bridge -d link` to verify that the Ethernet port is listed, with `master br0`.  If it isn't, run `sudo iiab-network` again: the first run can still treat that port as the WAN side, if it was previously used for Internet.

**WARNING:** This applies to **every** Ethernet port, except the one used for the WAN side.  IIAB will assign IP addresses to any device connected to these ports, so never plug them into your building's network.  To keep an Ethernet port out of this, use [`reserved_device`](#3-exclude-an-interface-from-br0).

**To undo this later**, setting `use_wired_slaves: False` isn't enough.  Also delete the files that IIAB created for these ports, and then reboot: `/etc/netplan/60-slave-*.yaml` or `/etc/systemd/network/IIAB-Slave-*.network`

See also: [#4448](https://github.com/iiab/iiab/issues/4448), [#3385](https://github.com/iiab/iiab/issues/3385), [PR #4390](https://github.com/iiab/iiab/pull/4390), [PR #4597](https://github.com/iiab/iiab/pull/4597)

### 10. External Antenna

Here is an August 2025 example, that should be helpful to many others: [#4055](https://github.com/iiab/iiab/issues/4055)

The most important lesson being to set `wifi_up_down: False` in /etc/iiab/local_vars.yml when using a USB antenna, like the Panda Wireless PAU09 N600.

<a name="10-netplan"></a>

### 11. Netplan

[Netplan](https://netplan.io) configures network interfaces during every boot, on OS's like Ubuntu and Linux Mint.  It reads the files in `/etc/netplan`, and passes their settings to [systemd-networkd](https://www.freedesktop.org/software/systemd/man/latest/systemd-networkd.service.html) or [NetworkManager](https://networkmanager.dev/).  Raspberry Pi OS [also includes Netplan](https://www.raspberrypi.com/news/cloud-init-on-raspberry-pi-os/), which it uses together with NetworkManager.

`sudo iiab-network` creates these files.  Please don't edit them, as they are overwritten each time it runs:

| File in `/etc/netplan` | Purpose |
|:-----|:--------|
| `60-iiab.yaml` | Creates the bridge (`br0`), with IP address `10.10.10.10` |
| `60-WiFi.yaml` | Adds the Wi-Fi hotspot to the bridge |
| `60-slave-<interface>.yaml` | Adds an Ethernet port to the bridge, if [`use_wired_slaves: True`](#9-optionally-attach-a-wi-fi-access-point-or-ethernet-router-lan-side) |
| `60-BT-iiab.yaml` | Adds [Bluetooth](#bluetooth) to the bridge, if `bluetooth_enabled: True` |

On Ubuntu, if IIAB's installer finds `50-cloud-init.yaml`, it renames it to `02-iiab-config.yaml` and disables cloud-init.  To change your WAN side settings later, edit that file and then run `sudo netplan apply`

See also:

- `/etc/netplan` examples within [IIAB Platforms > Operating Systems](https://github.com/iiab/iiab/wiki/IIAB-Platforms#ubuntu-2604)
- Netplan's own [examples](https://github.com/canonical/netplan/tree/main/examples) and [FAQ](https://netplan.io/faq)
- [Ubuntu's Network Configuration](https://ubuntu.com/server/docs/network-configuration/) doc

## DNS

[dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html) provides DNS (name resolution) and DHCP (IP addresses) to [LAN side](#three-network-modes) devices.  In _Appliance_ mode there is no LAN side, so IIAB doesn't start it.

- dnsmasq resolves names like `box` and `box.lan` itself.  It sends all other lookups to [systemd-resolved](https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html) (127.0.0.53) which IIAB installs and turns on.  Or to your own choice of DNS server, if you set `wan_nameserver` in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
- By default, all LAN side devices get their DNS answers from IIAB, whatever DNS server they are set to use.  See [Can Client Devices Reach the Internet?](#can-client-devices-reach-the-internet)
- While the [Captive Portal](https://wiki.iiab.io/go/FAQ#Captive_Portal_Administration:_What_tips_%26_tricks_exist%3F) is active, dnsmasq answers all other lookups itself.  Names that phones and laptops use to test for Internet access resolve to `198.51.100.1` (an unroutable test address) and other names resolve to IIAB.  This is done by `/etc/dnsmasq.d/capture`, which IIAB adds and removes automatically.  See the [Captive Portal README](https://github.com/iiab/iiab/tree/master/roles/captiveportal#readme).

To check on dnsmasq, run:

```
systemctl status dnsmasq
```

It's normal for this to say `disabled` next to `active (running)`.  IIAB starts dnsmasq when the bridge (`br0`) comes up, rather than at a fixed point during boot.  IIAB also makes systemd restart dnsmasq if it fails, using `/etc/systemd/system/dnsmasq.service.d/iiab.conf`

## List of Ports / Services

Many of the port numbers below can be changed when installing IIAB.  If you need to do this, look over the default ports in [default_vars.yml](https://github.com/iiab/iiab/blob/master/vars/default_vars.yml), and then override those that are necessary within [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)

The **WAN side** column shows which values of [`ports_externally_visible`](#choose-which-ports-are-open) open the port to your building's network.  "3+" means 3, 4 or 5.  On the **LAN side**, all ports are open except for databases.

| Protocol | Port | Service | WAN side |
|:--------:|:----:|:--------|:--------:|
| TCP | 22 | sshd | 1+ |
| TCP, UDP | 53 | dnsmasq (DNS) | LAN side only |
| UDP | 67 | dnsmasq (DHCP) | LAN side only |
| TCP | 80 | [NGINX](https://github.com/iiab/iiab/tree/master/roles/nginx#readme): home page, Admin Console and most web apps | 2+ |
| TCP | 83 | PBX: FreePBX's web interface | 3+ if enabled |
| UDP | 137, 138 | Samba | 4+ (see below) |
| TCP | 139, 445 | Samba | 4+ (see below) |
| TCP | 631 | CUPS (printing) | 3+ |
| TCP | 1880 | Node-RED | 3+ |
| TCP | 1883 | Mosquitto | 3+ |
| TCP | 2222 | Forgejo (SSH) | 5 |
| TCP | 3000 | Kiwix | 3+ |
| TCP | 3128, 3129 | Squid | 5 |
| TCP | 3300 | Forgejo | Never: only listens on 127.0.0.1 |
| TCP | 3306 | MariaDB (MySQL) | Never: database |
| TCP | 4244 | Internet Archive | 3+ if enabled |
| TCP | 4949 | Munin | 5 |
| UDP | 5060, 5160, 5161, 10000-20000 | PBX: Asterisk phone calls | 3+ if enabled |
| UDP | 5353 | Avahi (mDNS, Bonjour) | Always |
| TCP | 5432 | PostgreSQL | Never: database |
| UDP | 5959-5970 | [remote.it](https://github.com/iiab/iiab/tree/master/roles/remoteit#readme) | Outbound traffic |
| TCP | 8000 | JupyterHub | 3+ |
| TCP | 8009 | Kolibri | 3+ |
| TCP | 8080 | Calibre | 3+ |
| TCP | 8083 | Calibre-Web | 3+ |
| TCP | 8089 | Sugarizer | 3+ |
| TCP | 9091 | Transmission (web interface) | 3+ |
| TCP | 10000-10499, 12080 (main), 12443 | AzuraCast | 3+ if enabled |
| TCP | 27017 | MongoDB (if used by Sugarizer) | Never: only listens on 127.0.0.1 |
| TCP | 27701 | Anki sync server [[PROPOSED]](https://github.com/iiab/iiab/pull/4389) | |
| UDP | 30000 | Luanti (formerly Minetest) | 3+ |
| TCP | 51413 | Transmission (BitTorrent peers) | 3+ if enabled |
| TCP | 61734 | Gitea | 5 |

- **Admin Console and Captive Portal** don't use ports of their own.  NGINX passes requests to them using the Unix sockets `/run/admin-console/gunicorn.sock` and `/run/captiveportal/gunicorn.sock`
- **Samba** itself only accepts devices with a 10.10.10.x address, so opening its ports on the WAN side isn't enough.  See `hosts allow` in [smb.conf.j2](https://github.com/iiab/iiab/blob/master/roles/samba/templates/smb.conf.j2).
- **No longer used by IIAB**: 873 (xs-rsync), 1194 and 1705 (OpenVPN), 3130 (DansGuardian), 4369, 5222, 5223, 5280 and 47893 (ejabberd), 8006 to 8008 (KA Lite), 8010 (Calibre, alongside idmgr), 8090 (Apache), 9090 (Captive Portal).  Some of these can still be in use on older IIAB's.

<a name="firewall-iptables"></a>

## Firewall (ufw)

IIAB's firewall is [ufw](https://help.ubuntu.com/community/UFW) (Uncomplicated Firewall).  It replaced iptables-persistent in [PR #4614](https://github.com/iiab/iiab/pull/4614).  IIAB sets it up using the `iiab-gen-iptables` command, which runs automatically as part of `sudo iiab-network`

- **[LAN side](#three-network-modes)**: Devices can reach all of IIAB's ports, except databases (ports 111, 3306, 5432 and 5984).
- **[WAN side](#three-network-modes)**: Everything is blocked, except for the ports that you choose to open just below.
- **From the LAN side to the Internet**: Refused, unless [you allow it](#can-client-devices-reach-the-internet).

### Choose Which Ports Are Open

Set `ports_externally_visible` in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) to one of these values, to choose what your building's network can reach.  **In _Appliance_ mode, this applies to all devices**, as there is no LAN side.

| Value | Opens on the WAN side |
|:-----:|:----------------------|
| `0` | Nothing |
| `1` | SSH |
| `2` | SSH and web (port 80), which includes Admin Console |
| `3` | **DEFAULT**: SSH, web and common IIAB services like Kiwix, Kolibri and Calibre-Web.  See ["3+" in the list of ports](#list-of-ports--services). |
| `4` | All of the above, and Samba |
| `5` | Everything except databases |

Then run `sudo iiab-network` to put this into effect.

With value `3` or higher, ports marked "3+" are opened even if you haven't installed that app.  Ports marked "3+ if enabled" are only opened if the app is enabled.

IPv6: On the WAN side, only these are open over IPv6: web, Transmission's BitTorrent port, Internet Archive and PBX.  Everything else, including SSH, is only open over IPv4.

### Add Your Own Firewall Rules

Use `ufw` commands.  There's no need to edit IIAB's own `iiab-gen-iptables` template any more: IIAB labels its rules with the comment `iiab-gen-iptables`, and only ever replaces those.  Your own rules are kept.

In these examples, replace `eth0` with your WAN side interface.  (Run `grep WAN_DEVICE /etc/iiab/iiab.env` to see its name.)

To open a port on the WAN side, e.g. for SSH access to Forgejo:

```
sudo ufw allow in on eth0 to any port 2222 proto tcp comment 'Forgejo SSH'
```

To close a port that IIAB opens, e.g. for Kiwix:

```
sudo ufw prepend deny in on eth0 to any port 3000 comment 'No Kiwix on WAN'
```

`prepend` is needed because the first matching rule wins.  Do **not** add `proto tcp` to this one: ufw would then treat it as a duplicate of IIAB's own rule, and skip it.

To remove a rule, run `sudo ufw status numbered` to find its number, and then `sudo ufw delete NUMBER`

### Inspect the Firewall

| Command | What it shows |
|:--------|:--------------|
| `sudo ufw status verbose` | Firewall rules |
| `sudo iptables -t nat -S` | Redirects and Internet sharing, which `ufw status` doesn't show.  `MASQUERADE` means that Internet sharing is on. |
| `sudo iptables-save`<br>`sudo ip6tables-save` | Everything, for IPv4 and IPv6 |
| `sudo iiab-gen-iptables --verbose` | Rebuilds the firewall, showing each step |

ufw logs blocked traffic by default.  To see it, run `sudo dmesg | grep UFW`.  If this fills up your logs, run `sudo ufw logging off`

### If Your Internet Connection Changes

IIAB opens WAN side ports on each interface that has a default route (i.e. a connection to a router) at the time.  If you later connect your IIAB in another way, e.g. with a USB Ethernet adapter, or Wi-Fi instead of Ethernet, then the new connection starts out fully blocked, including SSH.  To fix this, run:

```
sudo iiab-gen-iptables
```

- **In _Appliance_ mode**, make sure that your IIAB is connected to its network before you run this.  Otherwise no ports are opened at all, and you'll need a screen and keyboard to log in.
- IIAB supports up to 2 such connections at once.  If there are more, `sudo iiab-network` stops with an error.

### Turn the Firewall Off

To turn off the firewall, run `sudo ufw disable`

This also turns off [Internet sharing](#can-client-devices-reach-the-internet) and the [Captive Portal](https://wiki.iiab.io/go/FAQ#Captive_Portal_Administration:_What_tips_%26_tricks_exist%3F)'s redirects, from the next reboot onwards.

To turn it back on, run `sudo ufw enable`.  It's also turned back on by `iiab-gen-iptables`, `iiab-network`, `iiab-internet-on` and `iiab-internet-off`.

If you'd rather manage your own firewall, see [Can I Opt Out of Networking?](#8-can-i-opt-out-of-networking)

NOTE: Docker sets up its own firewall rules, that [bypass ufw](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw).  So if Docker is installed (e.g. for AzuraCast) `iiab-gen-iptables` also manages Docker's `DOCKER-USER` chain, and replaces any rules that you put there.

### Upgrade an Older IIAB to ufw

If your IIAB was installed before [PR #4614](https://github.com/iiab/iiab/pull/4614), `sudo iiab-network` will stop and ask you to run the following, once you've updated IIAB's code:

```
cd /opt/iiab/iiab
sudo ./runrole --reinstall network
sudo reboot
```

This installs ufw and removes iptables-persistent.  Customizations that you made in `/etc/iptables/rules.v4`, or in your own copy of `iiab-gen-iptables`, need to be redone as [ufw rules](#add-your-own-firewall-rules).

**_Please also read ["Any other networking tips?"](https://wiki.iiab.io/go/FAQ#Any_other_networking_tips%3F) within [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ)_**
