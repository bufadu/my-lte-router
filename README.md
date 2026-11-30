# Building a 4G/LTE OpenWrt router on the Seeed ODYSSEY-X86J4105

Step-by-step notes for turning a **Seeed Studio ODYSSEY-X86J4105** into an OpenWrt router with Ethernet, a Wi-Fi access point and an **internal Quectel EM12-G** LTE modem on the **Orange France** network (native IPv6 + IPv4 via 464XLAT).

Everything below was carried out and validated on real hardware. It also documents a hardware conflict (both Ethernet ports disappearing when the modem sits in the internal M.2 slot) and how it was fixed by masking three pins of the module.

| Item | Value |
|---|---|
| Board | Seeed Studio ODYSSEY-X86J4105 (Celeron J4105, 8 GB RAM, 64 GB eMMC) |
| OS | OpenWrt 25.12.5, target `x86/64`, package manager `apk` |
| Wi-Fi | Onboard Intel Wireless-AC 9560 (CNVi), driver `iwlwifi`, AP on 2.4 GHz |
| Ethernet | 2 onboard Gigabit ports: `eth0` = LAN, `eth1` = WAN |
| Modem | Quectel EM12-G (LTE Cat 12), firmware `EM12GPAR01A21M4G_01.200.01.200`, internal M.2 B-key slot |
| Operator | Orange France: IPv6 (APN `orange`) + IPv4 via 464XLAT |
| BIOS / EC | `SD-BS-CJ41G-300-101-K` / `SD-EC-CJ41G-M-101-R` |

> [!NOTE]
> SSIDs, passwords and IP addresses in this document are examples. IPv6 addresses use the documentation prefix `2001:db8::/32`; replace them with your own values.

## Contents

1. [Overview](#1-overview)
2. [Installing OpenWrt on the internal eMMC](#2-installing-openwrt-on-the-internal-emmc)
3. [Ethernet and Wi-Fi](#3-ethernet-and-wi-fi)
4. [Quectel EM12-G 4G modem on Orange France](#4-quectel-em12-g-4g-modem-on-orange-france)
5. [Modem monitoring](#5-modem-monitoring)
6. [Updating the BIOS and the Embedded Controller](#6-updating-the-bios-and-the-embedded-controller)
7. [Ethernet ports disappear with the modem in the M.2 slot](#7-ethernet-ports-disappear-with-the-modem-in-the-m2-slot)
8. [Appendix A: reference configuration](#appendix-a-reference-configuration)
9. [Appendix B: useful commands](#appendix-b-useful-commands)

---

## 1. Overview

### 1.1 Final configuration

| Interface | Device | Role |
|---|---|---|
| `lan` | `br-lan` (`eth0` + `phy0-ap0`) | Local network, 10.0.0.254/24, DHCP server |
| `wan` / `wan6` | `eth1` | Wired uplink (DHCP from the ISP box) |
| Wi-Fi AP | `phy0-ap0` | 2.4 GHz access point bridged into `br-lan` |
| `mobile` | `wwan0` (`/dev/cdc-wdm0`) | 4G data session, QMI, APN `orange`, native IPv6 |
| `mobile464` | `464-mobile464` | IPv4 over the IPv6-only mobile link (464XLAT, NAT64 prefix `64:ff9b::/96`) |

### 1.2 Conventions

- All commands are run as **root** on the router, over SSH or on the local console.
- If you lose network access, plug an **HDMI monitor and a USB keyboard** into the ODYSSEY: OpenWrt x86 shows a console on screen (press Enter to get a prompt).
- Since OpenWrt 25.x the package manager is **apk**.
- The BusyBox shell (ash) has no `!!` history expansion: chain commands with `;` instead.

| opkg (old) | apk (OpenWrt 25.x) |
|---|---|
| `opkg update` | `apk update` |
| `opkg install pkg` | `apk add pkg` |
| `opkg remove pkg` | `apk del pkg` |
| `opkg list \| grep x` | `apk search x` |
| `opkg list-installed` | `apk info` |
| `opkg files pkg` | `apk info -L pkg` |

---

## 2. Installing OpenWrt on the internal eMMC

The image is written directly to the eMMC from an OpenWrt system booted from a USB stick, then the boot order is switched to the eMMC.

> [!CAUTION]
> Everything on the eMMC (for example the pre-installed Windows) is erased.

### 2.1 Identify the eMMC

```sh
cat /proc/partitions
ls /dev/mmcblk*
```

The eMMC is `/dev/mmcblk0` (about 64 GB). Ignore `mmcblk0boot0`, `mmcblk0boot1` and `mmcblk0rpmb`: they are internal eMMC areas.

### 2.2 Back up the configuration and the package list

```sh
sysupgrade -b /tmp/backup.tar.gz
apk info > /tmp/packages.txt
# copy both files off the router (they live in RAM), e.g. from your PC:
scp root@ROUTER_IP:/tmp/backup.tar.gz root@ROUTER_IP:/tmp/packages.txt .
```

### 2.3 Download the image

Check your release with `cat /etc/openwrt_release`, then download the **x86/64 generic squashfs combined EFI** image (the ODYSSEY boots in UEFI mode). The squashfs flavour gives you failsafe mode and factory reset (`firstboot`).

```sh
cd /tmp
V=25.12.5
wget https://downloads.openwrt.org/releases/$V/targets/x86/64/openwrt-$V-x86-64-generic-squashfs-combined-efi.img.gz
```

> [!TIP]
> The [OpenWrt Firmware Selector](https://firmware-selector.openwrt.org/) (profile "Generic x86/64") can build an image that already contains every package used in this guide. Packages baked into the squashfs survive a factory reset and make future upgrades much easier.

Package list used in this build:

```text
kmod-iwlwifi iwlwifi-firmware-iwl9000 wpad-basic-mbedtls iw
kmod-usb-net-qmi-wwan kmod-usb-serial-option kmod-usb-wdm uqmi luci-proto-qmi
usbutils pciutils picocom sms-tool 464xlat bind-dig curl
```

### 2.4 Write the image to the eMMC

```sh
gunzip -c openwrt-*-squashfs-combined-efi.img.gz | dd of=/dev/mmcblk0 bs=1M conv=fsync
sync
```

A `gzip: trailing garbage ignored` message is normal.

### 2.5 First boot from the eMMC

1. Power off with `poweroff`.
2. **Remove the USB stick.** If it holds the same image, both devices share the same partition identifiers and the kernel may mount the root file system from the stick instead of the eMMC.
3. Press **DEL** at power-on to enter the BIOS (or **F7** for the one-time boot menu) and put the eMMC first in the boot order.

### 2.6 Use the whole eMMC (squashfs)

By default the root partition is only about 100 MB. With squashfs, your changes live in an *overlay* stored right after the read-only system inside partition 2, and that overlay is formatted once at first boot. Two options:

**Option A: grow the overlay** (on a fresh install, before restoring the backup)

```sh
apk update && apk add parted
parted -f -s /dev/mmcblk0 resizepart 2 100%
reboot
# after the reboot: wipe the overlay so it is re-created at full size
firstboot -y && reboot
# check
df -h /overlay
```

> [!WARNING]
> `firstboot` erases the configuration and every package installed with apk. Do this right after flashing, then restore your backup.

**Option B: keep the system small and add a data partition**

```sh
apk update && apk add parted e2fsprogs block-mount
END=$(parted -s /dev/mmcblk0 unit MiB print | awk '/^ 2/{print $3}')
parted -s /dev/mmcblk0 -- mkpart data ext4 "$END" 100%
reboot
mkfs.ext4 -L data /dev/mmcblk0p3
block detect | uci import fstab
uci set fstab.@mount[-1].target='/mnt/data'
uci set fstab.@mount[-1].enabled='1'
uci commit fstab
block mount
```

> [!NOTE]
> On x86, `sysupgrade` writes the full image again when the disk partition table no longer matches the image. With option A the resize must be redone after a major upgrade; with option B the data stays on disk and the partition entry can be re-created at the same offsets.

### 2.7 Restore the configuration

```sh
# copy backup.tar.gz back to /tmp on the router, then:
sysupgrade -r /tmp/backup.tar.gz
reboot
# reinstall the packages you need (see packages.txt) unless they are in the image
```

---

## 3. Ethernet and Wi-Fi

### 3.1 Ethernet

OpenWrt x86 puts the first port (`eth0`) in the LAN bridge `br-lan` and uses the second port (`eth1`) as WAN (interfaces `wan` and `wan6`, DHCP client). In this build the LAN address is 10.0.0.254/24:

```sh
uci set network.lan.ipaddr='10.0.0.254'
uci set network.lan.netmask='255.255.255.0'
uci commit network
service network reload
# check which port is which
uci show network | grep -e device -e ports
ip link
```

> [!WARNING]
> Changing the LAN address cuts your current session if you are connected through the LAN: reconnect to the new address.

> [!CAUTION]
> Never set a gateway (`network.lan.gateway`, the "IPv4 gateway" field in LuCI) on the LAN interface. It creates a default route pointing to the router itself (`default via 10.0.0.254 dev br-lan`) that takes precedence over the real uplinks and kills all IPv4 Internet access. Leave the LAN `dns` option empty as well.

### 3.2 Wi-Fi driver (Intel Wireless-AC 9560)

The x86 images ship without the Intel Wi-Fi driver, its firmware, or hostapd:

```sh
apk update
apk add kmod-iwlwifi iwlwifi-firmware-iwl9000 wpad-basic-mbedtls iw
reboot
# after the reboot
dmesg | grep iwl
iw dev
iw list | grep -A8 "Supported interface modes" | grep -w AP
```

The last command must print `* AP`: the card supports access point mode.

### 3.3 Access point configuration

```sh
uci set wireless.radio0.disabled='0'
uci set wireless.radio0.country='FR'
uci set wireless.radio0.band='2g'
uci set wireless.radio0.channel='6'
uci set wireless.radio0.htmode='HT20'
uci set wireless.default_radio0.mode='ap'
uci set wireless.default_radio0.network='lan'
uci set wireless.default_radio0.ssid='MySSID'
uci set wireless.default_radio0.encryption='psk2'
uci set wireless.default_radio0.key='MyStrongPassphrase'
uci -q delete wireless.default_radio0.disabled
uci commit wireless
wifi reload
```

> [!WARNING]
> The default configuration disables the **interface** itself (`wireless.default_radio0.disabled='1'`), not only the radio. Enabling the radio is not enough: the `delete ... disabled` line is required, otherwise `iw dev` shows nothing.

> [!NOTE]
> Intel cards enforce their own regulatory rules (LAR) and refuse to initiate radiation on 5 GHz channels, so with `iwlwifi` the access point only works on **2.4 GHz**. Use channel 1, 6 or 11. 5 GHz still works in client mode. For a real 5 GHz AP, replace the card with a MediaTek (mt7915) or Atheros (ath10k) M.2 card.

### 3.4 DHCP and checks

```sh
uci show dhcp.lan | grep -e ignore -e start -e limit   # no ignore='1' line expected
iw dev                                                 # phy0-ap0, type AP, channel 6
ip a show br-lan | head -1                             # UP,LOWER_UP
logread | grep -i -e hostapd -e phy0-ap0 | tail -10   # look for AP-ENABLED
```

Clients should receive an address between 10.0.0.100 and 10.0.0.249, plus an IPv6 address from the prefix announced on `br-lan`.

---

## 4. Quectel EM12-G 4G modem on Orange France

### 4.1 Packages

```sh
apk update
apk add kmod-usb-net-qmi-wwan kmod-usb-serial-option kmod-usb-wdm \
        uqmi luci-proto-qmi usbutils picocom sms-tool
```

> [!NOTE]
> The `sms-tool` package installs the binary as `sms_tool` (underscore). Do not install ModemManager alongside uqmi: both would fight over `/dev/cdc-wdm0`.

### 4.2 Detection and USB ports

```sh
lsusb | grep 2c7c          # 2c7c:0512 Quectel Wireless Solutions EM12-G
lsusb -t                   # which kernel driver is bound to each USB interface
ls /dev/ttyUSB* /dev/cdc-wdm* 2>/dev/null
```

| Port | Quectel function | AT commands | Used for |
|---|---|---|---|
| `/dev/ttyUSB0` | Diagnostics (DM) | No | - |
| `/dev/ttyUSB1` | GNSS NMEA output | No | GPS sentences (after `AT+QGPS=1`) |
| `/dev/ttyUSB2` | AT port | Yes | Manual AT commands, luci-app-modemdata |
| `/dev/ttyUSB3` | Modem (PPP) port | Yes | luci-app-sms-tool-js |
| `/dev/cdc-wdm0` | QMI control | - | uqmi / OpenWrt `proto qmi` |
| `wwan0` | Network interface | - | Data traffic (raw-IP) |

### 4.3 Switch the modem to QMI mode

Symptom seen on this module: `/dev/ttyUSB0-3` exist but there is no `/dev/cdc-wdm0` and no `wwan0`; `lsusb -t` shows USB interfaces 8 and 9 with `Driver=[none]`. The module was not in QMI mode. Open the AT port:

```text
picocom -b 115200 /dev/ttyUSB2
AT+QCFG="usbnet"          (0 = QMI, 1 = ECM, 2 = MBIM, 3 = RNDIS)
AT+QCFG="usbnet",0
AT+CFUN=1,1               (modem reboots, wait ~30 s)
# exit picocom with Ctrl-A then Ctrl-X
```

```sh
ls /dev/cdc-wdm0
ip link | grep wwan
lsusb -t | grep qmi_wwan
```

The setting is stored in the modem: this is done only once.

### 4.4 SIM and network checks

```sh
sms_tool -d /dev/ttyUSB2 at 'AT+CPIN?'      # +CPIN: READY
sms_tool -d /dev/ttyUSB2 at 'AT+CSQ'        # first value > 10 (99 = no signal)
sms_tool -d /dev/ttyUSB2 at 'AT+CREG?'      # 0,1 registered / 0,5 roaming
sms_tool -d /dev/ttyUSB2 at 'AT+COPS?'      # operator name
uqmi -d /dev/cdc-wdm0 --get-pin-status
uqmi -d /dev/cdc-wdm0 --get-serving-system   # "registration": "registered"
uqmi -d /dev/cdc-wdm0 --get-signal-info
```

> [!NOTE]
> Antennas: connector **M** = main (TX/RX, mandatory), **D** = diversity (RX, strongly recommended for Cat 12), **G** = GNSS only. Never transmit without an antenna on M.

### 4.5 Orange France specifics

Orange runs its mobile network in **IPv6-only mode with NAT64/DNS64**. Tests on this SIM gave:

| APN | IP family | Result | Meaning |
|---|---|---|---|
| `orange` | IPv4 | Call failed | Current APN, IPv6 only |
| `orange.fr` | IPv4 | Connected | Legacy APN, IPv4 only |
| `orange.fr` | IPv6 | Failed | No IPv6 on the legacy APN |
| `orange` | IPv6 | Connected | After setting the modem default profile (4.6) |

The target design is therefore: APN `orange` in IPv6, and IPv4 access through **464XLAT** (a CLAT on the router translating IPv4 to IPv6, Orange's NAT64 doing the reverse).

### 4.6 Set the modem default bearer profile

In LTE the modem attaches with its default context, **profile 1**. If that profile is IPv4-only or on another APN, IPv6 session requests are refused. The modem only accepts changes to profile 1 when the radio is off:

```text
picocom -b 115200 /dev/ttyUSB2
AT+CMEE=2                          (verbose errors)
AT+CGDCONT?                        (current profiles)
AT+CFUN=4                          (radio off)
AT+CGDCONT=1,"IPV4V6","orange"
AT+CFUN=1                          (radio on, wait ~20 s)
AT+CGDCONT?
AT+CGCONTRDP                       (APN and addresses actually obtained)
```

Expected: profile 1 = `"IPV4V6","orange"` and a `+CGCONTRDP` line with APN `orange` and an IPv6 address. The modem prints IPv6 addresses as 16 dotted decimal bytes, e.g. `32.1.13.184.0.0.0.0...` = `2001:0db8:0000:0000:...`.

> [!TIP]
> The `IPV4V6` profile type lets the network hand out whatever it supports; it is safer than strict `IPV6`.

### 4.7 OpenWrt interface `mobile`

```sh
uci set network.mobile=interface
uci set network.mobile.proto='qmi'
uci set network.mobile.device='/dev/cdc-wdm0'
uci set network.mobile.apn='orange'
uci set network.mobile.auth='none'
uci set network.mobile.pdptype='ipv6'
uci set network.mobile.metric='20'
# uci set network.mobile.pincode='XXXX'    # only if the SIM has a PIN
uci commit network

zone=$(uci show firewall | grep "name='wan'" | cut -d. -f2)
uci add_list firewall.$zone.network='mobile'
uci commit firewall
service firewall restart
ifup mobile
```

- `mobile` is the **logical** OpenWrt interface (used by `ifup`, `ifstatus` and LuCI); `wwan0` is the kernel device. `ifup wwan0` does not work.
- In LuCI, *Carrier: Absent* refers to the link state of `wwan0`, not to the mobile operator: it simply means no data session is established.
- *Failed to parse message data* and *notify_proto ... Permission denied* in the log are harmless noise from the QMI script.

```sh
ifstatus mobile | grep -e '"up"' -e '"address"'
logread -e "netifd: mobile" | tail -20
```

### 4.8 Source-specific IPv6 routing

OpenWrt installs IPv6 default routes restricted to a source prefix (`default from 2001:db8:x:y::/64 via ... dev wwan0`). A packet only uses that route if it already carries the 4G source address, so `ping -6 -I wwan0` fails with *Network unreachable*. Test with the source address instead:

```sh
ip -6 route | grep -e default -e wwan0
SRC=$(ip -6 addr show dev wwan0 scope global | awk '/inet6/{print $2}' | cut -d/ -f1)
ping -6 -c3 -I "$SRC" openwrt.org
```

Keeping source-specific routing is convenient: the router's own traffic keeps using `eth1`, while LAN clients using the 4G prefix go out through `wwan0`. The 4G `/64` prefix is also announced on `br-lan`, so LAN clients get Orange IPv6 addresses.

### 4.9 IPv4 through 464XLAT

**Find the NAT64 prefix.** Ask Orange's DNS64 for the special name `ipv4only.arpa` (RFC 7050). Use the DNS server shown by `+CGCONTRDP` / `ifstatus mobile`. The query must be sent with the 4G source address (mobile operators' resolvers only answer their own subscribers), hence `dig -b`:

```sh
apk add bind-dig
dig -b "$SRC" AAAA ipv4only.arpa @ORANGE_DNS_IPV6 +short
# 64:ff9b::c000:ab
# 64:ff9b::c000:aa      -> NAT64 prefix = 64:ff9b::/96 (the well-known prefix)
```

**Create the CLAT interface:**

```sh
apk add 464xlat
uci set network.mobile464=interface
uci set network.mobile464.proto='464xlat'
uci set network.mobile464.tunlink='mobile'
uci set network.mobile464.ip6prefix='64:ff9b::/96'
uci set network.mobile464.metric='20'
uci set network.mobile464.zone='wan'
uci commit network
zone=$(uci show firewall | grep "name='wan'" | cut -d. -f2)
uci add_list firewall.$zone.network='mobile464'
uci commit firewall
/etc/init.d/network restart
```

> [!WARNING]
> netifd only loads protocol handlers when it starts. After installing `464xlat`, `service network reload` is **not** enough: `ifstatus mobile464` then shows `"proto": "none"` and the error `NO_DEVICE`. A full `/etc/init.d/network restart` fixes it (it briefly cuts all links).

> [!IMPORTANT]
> `option zone 'wan'` on the 464xlat interface is **mandatory**. After translation, IPv6 packets enter the router through `464-mobile464` and leave through `wwan0`: both devices belong to the `wan` zone, so the firewall sees *wan to wan* forwarding, which the zone's `forward='DROP'` policy blocks. The 464xlat script adds an ACCEPT rule for its translated traffic, but **only if it knows the zone**. Without it, IPv4 ping still works (thanks to the default *Allow-ICMPv6-Forward* rule) while every TCP connection hangs.

```sh
ifstatus mobile464 | grep -e '"up"' -e '"proto"'
ip a show dev 464-mobile464
fw4 print | grep -i 464          # expect an "ip6 saddr ... accept" rule tagged ubus:mobile464
ping -4 -c3 -I 464-mobile464 1.1.1.1
curl -4 -m 10 -s -o /dev/null -w '%{http_code}\n' http://openwrt.org   # expect 301
```

Test with `curl` (TCP), not only with `ping`: ICMP can work while TCP is blocked.

If `mobile464` stays *pending*, the CLAT is waiting for a plain IPv6 default route on its tunnel link. In that case set `sourcefilter='0'` on `mobile` (and on `wan6`, giving `mobile` a higher metric such as 1000 so the wired link stays preferred), then reload the network.

### 4.10 Fallback: IPv4-only session

If IPv6 is not needed, the legacy APN still provides plain IPv4 (no 464XLAT required):

```sh
uci set network.mobile.apn='orange.fr'
uci set network.mobile.pdptype='ipv4'
uci commit network
ifup mobile
```

### 4.11 Troubleshooting

| Symptom | Cause / fix |
|---|---|
| No `/dev/cdc-wdm0`, USB interfaces 8/9 without driver | Modem not in QMI mode: `AT+QCFG="usbnet",0` then `AT+CFUN=1,1` |
| Log loops: *Unable to connect IPv4* | Wrong APN/IP family: on Orange, IPv4 needs `orange.fr`; `orange` is IPv6 only |
| Log loops: *Unable to connect IPv6* | APN without IPv6 (`orange.fr`): use APN `orange` with `pdptype ipv6` |
| Manual `--start-network`: "Call failed" | APN refused, or modem profile 1 not matching: `AT+CGDCONT=1,"IPV4V6","orange"` |
| `AT+CGDCONT` returns `ERROR` | Radio on: send `AT+CFUN=4` first; use `AT+CMEE=2` for details |
| `--stop-network` returns "No effect" | Nothing to stop; reset the modem: `uqmi -d /dev/cdc-wdm0 --set-device-operating-mode reset` |
| "searching" / not registered | Signal, antenna on M, or SIM problem; check `AT+CSQ` and `AT+CPIN?` |
| `mobile464`: proto none / `NO_DEVICE` | netifd not restarted after installing `464xlat` |
| IPv4 ping works but TCP hangs (`curl -4` stuck on *Trying...*); `tcpdump` shows the translated IPv6 SYN on `464-mobile464` but nothing on `wwan0` | Missing `option zone 'wan'` on `mobile464`: the translated traffic is dropped as wan-to-wan forwarding. `uci set network.mobile464.zone='wan'`, commit, `ifup mobile464` |
| No IPv4 at all; `ip route` shows `default via 10.0.0.254 dev br-lan` | A gateway was set on the LAN interface, creating a default route to the router itself: `uci delete network.lan.gateway`, commit, `service network reload` |
| LAN client gets an IP but uses an unexpected DNS (e.g. `127.0.0.1`) | Not a router issue: a local resolver on the client (NextDNS, VPN, DNS filter) or manual DNS servers. Check with `ipconfig getpacket en0` (macOS): the router does push `router` and `domain_name_server` = 10.0.0.254 |
| `ping -I wwan0`: Network unreachable | Source-specific routing: ping with `-I <IPv6 source address>` |
| `nslookup` to the Orange DNS times out | Query left through `eth1`; use `dig -b <4G source address>` |

### 4.12 Roaming (using the router abroad)

> [!IMPORTANT]
> **This section has not been tested.** It describes what is expected to happen based on how the setup works and on Orange's public documentation. Please test before relying on it, and feel free to open an issue or a pull request with your results.

**What should work as is**

- The EM12-G is a global module covering the LTE bands used in Europe and most other regions.
- The OpenWrt QMI script accepts a roaming registration: `uqmi -d /dev/cdc-wdm0 --get-serving-system` shows `"roaming": true` and the connection is not blocked.
- Roaming data is normally routed back to Orange's core network in France, so the `orange` APN remains valid.

**The weak point: IPv6-only**

The `mobile` interface uses `pdptype='ipv6'` and IPv4 depends entirely on 464XLAT. Not every visited network supports IPv6 data sessions. Orange itself lists IPv6 roaming as a known issue, and the French regulator (Arcep) advises phone users to select IPv6 for the Orange APN but **IPv4/IPv6** as the *roaming* APN protocol. In other words, abroad the network may only provide IPv4, and the IPv6 session would fail in a loop (*Unable to connect IPv6* in the log).

A single setting cannot cover both cases: in France the `orange` APN refuses IPv4, and with `pdptype='ipv4v6'` the QMI script drops the whole connection as soon as one of the two families fails.

**Before travelling**

1. **Check the mobile plan.** Roaming must be included. Inside the EU it is usually included at domestic prices within a data allowance; outside the EU it is often charged or blocked by default.
2. **Check that the modem allows roaming:**

   ```sh
   sms_tool -d /dev/ttyUSB3 at 'AT+QCFG="roamservice"'
   ```

   `255` (automatic) or `2` (enabled) is fine. If the answer is `1` (disabled):

   ```sh
   sms_tool -d /dev/ttyUSB3 at 'AT+QCFG="roamservice",2,1'
   ```

3. **If the connection fails abroad, switch to IPv4:**

   ```sh
   # abroad, if the log shows "Unable to connect IPv6"
   uci set network.mobile.pdptype='ipv4'
   uci commit network; ifup mobile

   # back home
   uci set network.mobile.pdptype='ipv6'
   uci commit network; ifup mobile
   ```

   In IPv4 mode `mobile464` simply stays inactive, since IPv4 is provided directly. If the `orange` APN also refuses IPv4 in the visited country, try the legacy APN `orange.fr`.

4. **If the modem picks the wrong network**, force an operator with the `plmn` option (MCC+MNC of the visited network, e.g. `21407`), and remove it when back home:

   ```sh
   uci set network.mobile.plmn='21407'
   uci commit network; ifup mobile
   # back home
   uci delete network.mobile.plmn
   uci commit network; ifup mobile
   ```

> [!TIP]
> Try the IPv4 switch at home before leaving (it should fail on the `orange` APN and work on `orange.fr`), so you know the commands work and how to revert them.

---

## 5. Modem monitoring

### 5.1 Command line

```sh
uqmi -d /dev/cdc-wdm0 --get-signal-info                 # RSRP / RSRQ / SINR
sms_tool -d /dev/ttyUSB2 at 'AT+QENG="servingcell"'     # band, cell, signal
sms_tool -d /dev/ttyUSB2 at 'AT+QCAINFO'                # carrier aggregation
sms_tool -d /dev/ttyUSB2 at 'AT+QGMR'                   # firmware version
```

Fields of an LTE `AT+QENG="servingcell"` answer:

```text
+QENG: "servingcell",<state>,"LTE",<FDD|TDD>,<MCC>,<MNC>,<cellID>,<PCI>,<EARFCN>,<band>,
       <UL_bw>,<DL_bw>,<TAC>,<RSRP>,<RSRQ>,<RSSI>,<SINR>,<CQI>,<tx_power>,<srxlev>
```

| Field | Meaning |
|---|---|
| state | `NOCONN` = registered and idle, `CONNECT` = data flowing |
| MCC / MNC | `208` / `01` = Orange France |
| cellID (hex) | eNodeB ID = cellID / 256, sector = cellID % 256 |
| EARFCN / band | e.g. EARFCN 1200-1949 = band 3 (1800 MHz) |
| UL / DL bandwidth | 0 = 1.4, 1 = 3, 2 = 5, 3 = 10, 4 = 15, 5 = 20 MHz |
| RSRP | above -100 dBm good, below -110 dBm weak |

> [!CAUTION]
> Cell ID, PCI and TAC identify the cell you are connected to, and therefore your approximate location. Do not publish them.

`AT+QCAINFO` returns nothing while the modem is idle: carrier aggregation only appears during a transfer. Generate traffic through the 4G link, then query:

```sh
apk add curl
SRC=$(ip -6 addr show dev wwan0 scope global | awk '/inet6/{print $2}' | cut -d/ -f1)
curl -6 --interface "$SRC" -o /dev/null https://proof.ovh.net/files/1Gb.dat &
sleep 5
sms_tool -d /dev/ttyUSB2 at 'AT+QCAINFO'    # one PCC line + one SCC line per extra carrier
kill %1
```

### 5.2 LuCI interface: luci-app-modemdata

[luci-app-modemdata](https://github.com/4IceG/luci-app-modemdata) (by 4IceG) is a LuCI front-end for the [modemdata](https://github.com/obsy/modemdata) backend (by obsy). It shows operator, band, RSRP/RSRQ/SINR, cell and carrier aggregation. The EM12-G (`2c7c:0512`) is supported in serial mode. The packages are not in the official OpenWrt 25.12 feeds; `noarch` apk builds are published at `https://dl.eko.one.pl/packages/apk/noarch/`.

```sh
# list the relevant files
wget -qO- https://dl.eko.one.pl/packages/apk/noarch/ \
  | grep -o 'href="[^"]*"' | cut -d'"' -f2 | grep -i -e modemdata -e packages.adb

# download the files shown above and install them (names are examples)
cd /tmp
BASE=https://dl.eko.one.pl/packages/apk/noarch
wget $BASE/modemdata-XXXX.apk
wget $BASE/luci-app-modemdata-XXXX.apk
wget $BASE/luci-i18n-modemdata-fr-XXXX.apk          # optional translation
apk add --allow-untrusted ./modemdata-*.apk ./luci-app-modemdata-*.apk

rm -rf /tmp/luci-*
service rpcd restart
```

Alternatively, if `packages.adb` is present, add the repository so that `apk upgrade` keeps the packages up to date:

```sh
echo "https://dl.eko.one.pl/packages/apk/noarch/packages.adb" > /etc/apk/repositories.d/eko.list
apk update --allow-untrusted
apk add --allow-untrusted luci-app-modemdata
```

> [!WARNING]
> `--allow-untrusted` disables signature checks for these packages (the eko.one.pl signing key is not installed). Only use repositories you trust.

After a browser refresh (Ctrl+F5) a **Modem** menu appears. On first use it reports *no modem detected* and redirects to the modem definition page. Add:

| Field | Value |
|---|---|
| Name | EM12-G |
| Connection type | Serial (AT commands) |
| Port | `/dev/ttyUSB2` |
| Network interface (if asked) | `mobile` |

> [!NOTE]
> The page layout is designed for the default `luci-theme-bootstrap`. Close any picocom session on `ttyUSB2` while using it.

### 5.3 SMS: luci-app-sms-tool-js

Set **`/dev/ttyUSB3`** in every port field (read SMS, send SMS, USSD, AT commands). Both `ttyUSB2` and `ttyUSB3` accept AT commands, but luci-app-modemdata polls `ttyUSB2` regularly; using a different port avoids garbled answers.

```sh
sms_tool -d /dev/ttyUSB3 at 'ATI'          # must answer Quectel EM12
sms_tool -d /dev/ttyUSB3 at 'AT+CPMS?'     # SMS storage: SM (SIM) or ME (modem)
```

---

## 6. Updating the BIOS and the Embedded Controller

The board shipped with BIOS `SD-BS-CJ41G-M-101-E` (2020-01-07), the oldest version in Seeed's history. It was updated to the latest releases published on the [Seeed wiki](https://wiki.seeedstudio.com/ODYSSEY-X86J4105-Updating-Firmware/).

| Component | Before | After |
|---|---|---|
| BIOS | `SD-BS-CJ41G-M-101-E` (2020-01-07) | `SD-BS-CJ41G-300-101-K` (2022-07-26) |
| EC | older release | `SD-EC-CJ41G-M-101-R` (2022-07-26) |

The naming change (`-M-` to `-300-`) is only a new series: M-101-E, M-101-G, M-101-K, 300-101-C, 300-101-F, 300-101-H, 300-101-K. M-101-K added Secure Boot and Wake on LAN; later releases are described as stability improvements.

> [!CAUTION]
> The wiki firmware is for the J4105 and J4125-**V1** only. Flashing it on a J4125-V2 bricks the board.

> [!NOTE]
> The "bifurcation" BIOS (available on request from Seeed tech support) splits the M.2 **M-key** x4 link into four x1 links for multiple PCIe devices. It is unrelated to the B-key modem slot and was not needed.

### 6.1 Preparation

- Download `SD-BS-CJ41G-300-101-K.zip` (BIOS) and `SD-EC-CJ41G-M-101-R.zip` (EC). Careful: the "Step 1" link of the wiki page still points to the older 300-101-H.
- Remove the 4G module from the M.2 slot during the update.
- The update wipes the BIOS settings: check the boot order (eMMC first) afterwards.
- The note about disabling eMMC before updating only applies to boards **without** eMMC.
- Never cut power during the procedure.

### 6.2 BIOS update

1. Format a USB stick as FAT32, unzip the BIOS archive and copy its content to the root of the stick.
2. Plug the stick, power on and keep pressing **F7** (boot manager).
3. Select **UEFI: Built-in EFI Shell**.
4. Type `BIOS.nsh` and press Enter. Wait for the success message.
5. Turn the board off with the power button, **unplug the DC jack and the RTC battery**, wait a couple of minutes, reconnect both and power on.
6. Be patient: the first boot after the update takes about **6 to 8 minutes**.

### 6.3 EC update

The Embedded Controller is a separate chip (power-on logic, power button, fan) with its own firmware. Its update starts automatically from the USB stick, without the EFI shell:

1. Format the stick as FAT32 (or delete the BIOS files), unzip the EC archive and copy its content to the root.
2. Power on while pressing **F7**.
3. Select the USB stick itself; if it appears twice, choose the entry starting with **UEFI** (not the EFI shell).
4. The flash starts by itself. Do not cut power. Reboot when it is finished.

### 6.4 Result

Both updates went fine and are recommended, but on their own they did **not** fix the Ethernet problem described in the next section.

---

## 7. Ethernet ports disappear with the modem in the M.2 slot

### 7.1 Symptom

With the EM12-G on an external USB adapter, everything works. Once the module is inserted in the internal **M.2 B-key** slot, both Ethernet ports are gone after boot: `ip link` only shows `lo`, `wwan0`, `br-lan` and the Wi-Fi interface. The modem itself is detected.

### 7.2 Diagnosis

`lspci` still lists the three PCIe root ports (`00:13.0` for the M.2 M-key slot, `00:14.0` and `00:14.1` for the two Ethernet controllers) but no device behind them (no `02:00.0` / `03:00.0`). The kernel log shows why:

```text
pci 0000:00:14.0: broken device, retraining non-functional downstream link at 2.5GT/s
pci 0000:00:14.0: retraining failed
pci 0000:00:14.1: broken device, retraining non-functional downstream link at 2.5GT/s
pci 0000:00:14.1: retraining failed
```

The root ports detect a device, but the PCIe links to both Ethernet chips never train, even when the kernel falls back to Gen1 speed. The following was tried **without success**:

| Attempt | Result |
|---|---|
| BIOS: PCI Express Clock Gating disabled | No change |
| BIOS: per-port PCIe speed / hot plug | No change (the kernel already retries at 2.5 GT/s) |
| `echo 1 > /sys/bus/pci/rescan` | Ethernet controllers still missing |
| Cold boot (power unplugged) | No change |
| BIOS 300-101-K and EC M-101-R update | No change |

### 7.3 Root cause

On this board the B-key slot only carries USB 2.0, SATA and the SIM (UIM). The modem, however, drives the PCIe sideband pins of the M.2 connector: **PERST#** (pin 50), **CLKREQ#** (pin 52) and **PEWAKE#** (pin 54). These signals are evidently shared on the board with the Ethernet controllers' PCIe links, and the module holds them in a state that prevents those links from coming up. In this slot the modem works over USB 2.0 and needs none of these pins.

### 7.4 Fix: mask pins 50, 52 and 54 with Kapton tape

Insulating the three contacts on the module's edge connector with a thin strip of Kapton (polyimide) tape solved the problem completely: both Ethernet ports and the modem work together.

```text
M.2 key B edge connector of the module (not to scale)

                      short side     notch     long side
                     (pins 1-11)     (12-19)   (pins 20-75)
Label side (odd)   :  1 3 5 7 9 11 | ------- | 21 23 ... 47 49 51 53 55 57 ... 73 75
Other side (even)  :  2 4 6 8 10   | ------- | 20 22 ... 46 48 50 52 54 56 ... 72 74
                                                               ^^^^^^^^
                                                            mask 50, 52, 54
```

**Locating the pins.** Count the gold contacts starting from the notch. The notch is off-centre: the short side carries pins 1-11 (odd) and 2-10 (even). On the even side (the side without the label), the first contact after the notch is pin 20.

| Pin | Signal | Counting from the notch (pin 20 = 1st) | Counting from the far end (pin 74 = 1st) |
|---|---|---|---|
| 50 | PERST# | 16th contact | 13th contact |
| 52 | CLKREQ# | 17th contact | 12th contact |
| 54 | PEWAKE# | 18th contact | 11th contact |

The three pins are adjacent on the same side, so one strip of tape covers them.

**Pins that must never be covered:**

| Pins | Function |
|---|---|
| 7, 9 | USB 2.0 D+ / D- (data path of the modem in this slot) |
| 2, 4, 70, 72, 74 | 3.3 V power |
| 30, 32, 34, 36 | SIM (UIM reset, clock, data, power) |
| 6 | FULL_CARD_POWER_OFF# |
| 67 | RESET# |
| all GND pins | Ground |

**Procedure:**

1. Power the ODYSSEY off and unplug the power supply.
2. Remove the module. Use a magnifier (or a phone camera zoom) and count the contacts twice.
3. Cut a narrow strip of Kapton tape with a cutter on a smooth surface. It must cover contacts 50, 52 and 54 over their full height without overlapping pin 48 or pin 56.
4. Press the tape flat so it cannot lift or slide when the module is inserted.
5. Re-insert and screw the module, then do a cold boot.
6. Check the result (below).

> [!WARNING]
> Confirm the pin numbering with Quectel's *EM12 Hardware Design* document before cutting tape. The numbering here follows the M.2 key B standard (odd pins on the top/label side). If a strip overlaps a needed pin, the module may simply not be detected: remove the tape and start again.

> [!NOTE]
> If masking 50/52/54 had not been enough, the next candidates would have been the PCIe/USB 3.0 data lanes (29, 31, 35, 37, 41, 43, 47, 49) and the reference clock (53, 55). It was not needed here.

**Verification:**

```sh
dmesg | grep -i retraining          # no output expected
lspci | grep -i ether               # both Ethernet controllers listed
ip link | grep -e eth -e wwan       # eth0, eth1 and wwan0
lsusb | grep 2c7c                   # the modem (2c7c:0512)
ifstatus mobile | grep '"up"'       # "up": true
ifstatus mobile464 | grep '"up"'    # "up": true
```

Also check that `eth0` and `eth1` are still the expected physical ports (LAN / WAN).

> [!TIP]
> Kapton withstands heat well. Avoid removing and re-inserting the module often, and put a note inside the case: this fix is easy to forget if the module is ever replaced.

---

## Appendix A: reference configuration

### A.1 `/etc/config/network` (cellular part)

```text
config interface 'mobile'
        option proto 'qmi'
        option device '/dev/cdc-wdm0'
        option apn 'orange'
        option auth 'none'
        option pdptype 'ipv6'
        option metric '20'

config interface 'mobile464'
        option proto '464xlat'
        option tunlink 'mobile'
        option ip6prefix '64:ff9b::/96'
        option metric '20'
        option zone 'wan'
```

### A.2 `/etc/config/wireless`

```text
config wifi-device 'radio0'
        option type 'mac80211'
        option path 'pci0000:00/0000:00:0c.0'
        option band '2g'
        option channel '6'
        option htmode 'HT20'
        option country 'FR'
        option disabled '0'

config wifi-iface 'default_radio0'
        option device 'radio0'
        option network 'lan'
        option mode 'ap'
        option ssid 'MySSID'
        option encryption 'psk2'
        option key 'MyStrongPassphrase'
```

### A.3 Firewall

The `wan` zone must list `wan`, `wan6`, `mobile` and `mobile464` so that NAT and the input policy apply to the cellular link:

```sh
uci show firewall | grep -A3 "name='wan'"
```

---

## Appendix B: useful commands

| Purpose | Command |
|---|---|
| Modem identity / firmware | `sms_tool -d /dev/ttyUSB3 at 'ATI'` / `'AT+QGMR'` |
| USB network mode | `AT+QCFG="usbnet"` (0 = QMI) |
| Reset the modem | `uqmi -d /dev/cdc-wdm0 --set-device-operating-mode reset` |
| Radio state | `uqmi -d /dev/cdc-wdm0 --get-device-operating-mode` |
| Registration | `uqmi -d /dev/cdc-wdm0 --get-serving-system` |
| Data session | `uqmi -d /dev/cdc-wdm0 --get-data-status` |
| Interface logs | `logread -e "netifd: mobile" \| tail -20` |
| NAT64 prefix | `dig -b SRC AAAA ipv4only.arpa @ORANGE_DNS_IPV6 +short` |
| PCIe link problems | `dmesg \| grep -i -e retraining -e "0000:0[23]:00"` |
| Wi-Fi AP state | `iw dev ; logread \| grep -i hostapd` |
| Reload LuCI apps | `rm -rf /tmp/luci-* ; service rpcd restart` |

> [!IMPORTANT]
> Before sharing logs or screenshots publicly, remove IMEI, IMSI, ICCID (SIM number), phone number, MAC addresses, public IP addresses and cell identifiers (cell ID, PCI, TAC).

## Credits

- [OpenWrt](https://openwrt.org/)
- [luci-app-modemdata](https://github.com/4IceG/luci-app-modemdata) and [Modem-extras](https://github.com/4IceG/Modem-extras) by 4IceG
- [modemdata](https://github.com/obsy/modemdata) by obsy (Cezary Jackiewicz)
- [Seeed Studio wiki](https://wiki.seeedstudio.com/ODYSSEY-X86J4105/)
