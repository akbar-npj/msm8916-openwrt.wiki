# FAQ & Troubleshooting

Answers to the questions that come up most often. For the exhaustive reference,
see the [main README](https://github.com/akbar-npj/msm8916-openwrt/blob/main/README.md).

---

## Getting connected

**Q: I plugged it in — how do I reach it?**
The device presents a USB Ethernet interface and a USB serial port.
* Web UI: <http://192.168.8.1>
* SSH: `ssh root@192.168.8.1` (no password by default — set one!)
* USB serial console: `screen /dev/ttyACM0 115200`

**Q: There's no internet / no default route.**
Usually the cellular bearer didn't come up. Check:

```bash
ubus call network.interface.modem status      # bearer state
mmcli -L                                       # is ModemManager alive?
logread | grep -e carrier-autocfg -e himi-ok
```

If ModemManager isn't on the bus, restart it:
```bash
/etc/init.d/modemmanager restart
```
The `modem-bearer-watchdog` normally handles this automatically (see
[Modem Stability](Modem-Stability)).

**Q: Wi-Fi clients get an IPv6 address but IPv6 doesn't work, and Android says "connected, no internet".**
The LAN advertises an IPv6 prefix, but on many carriers the network only routes
the modem's own `/128` — so the address clients configure leads nowhere. Clients
prefer IPv6 and stall before falling back to IPv4.

Stop advertising it on the LAN:

```bash
uci set dhcp.lan.ra='disabled'
uci set dhcp.lan.dhcpv6='disabled'
uci set dhcp.lan.ndp='disabled'
uci commit dhcp
/etc/init.d/odhcpd restart
```

Clients go back to IPv4 only and reconnect normally. The router keeps its own
IPv6. This is a known limitation, not a bug in your unit — see
[`Docs/IPV6_ON_LAN.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/Docs/IPV6_ON_LAN.md)
for why, and for how to turn it back on if your carrier does hand out a usable
prefix.

**Q: I can't reach `192.168.8.1`.**
Your host may have picked a different USB interface. Check `ip addr` on the host
for an address like `192.168.8.x`, or use the USB serial console instead.

---

## Wi-Fi

**Q: Can I use it as a Wi-Fi *client* (STA) while also running the AP?**
**No — this is deliberately blocked.** The WCNSS firmware crashes if asked to run
a station and an AP at the same time (even on the same channel), which reboots
the AP and takes the modem down with it. The driver advertises an AP-only
interface combination so the tools refuse it up front. Use a second radio or a
wired uplink instead.

**Q: How do I set up WPA3?**
LuCI → *Network → Wireless → Edit → Wireless Security*, or via UCI. WPA2 clients
keep working alongside.

**Q: How many SSIDs can I run?**
Two AP interfaces on the one 2.4 GHz radio (e.g. main + guest).

**Q: Throughput collapses, or ping jumps into the hundreds of milliseconds, on a strong signal. How do I see what the radio is doing?**
Two knobs, both runtime-only and both back to normal after a reboot:

```sh
# every TX completion, the 100 ms ack timeout and every spurious-completion warning
echo 1 > /sys/module/wcn36xx/parameters/debug_mask
logread -f | grep wcn36xx

# override the rate-adaptation start rate (default -1 = leave the firmware table alone)
echo 0 > /sys/module/wcn36xx/parameters/ra_start_rate
wifi down; wifi up      # only a restart re-reads it — `wifi reload` does not
```

`debug_mask` is a bitmask; `1` is the transmit path, and it is chatty — put it
back to `0` when you are done. The driver also logs the chip it found and the
config table it used at every radio start:

```
wcn36xx: rf_id 0x3620, generic cfg table (45 entries), ra_start_rate -1
```

If the radio is degraded but the link is up, an **active** scan
(`iw dev <iface> scan`) resets the state on this chip; a passive one
(`scan passive`) does not. Treat it as a workaround rather than a cure — it
drops the link for a few seconds and it comes back on its own. It does not
reproduce on every unit or in every radio environment, so do not be surprised
if it changes nothing for you.

There is a third knob, for diagnosis only:

```sh
# re-send the rate-adaptation config to the firmware (no argument = table value 133)
echo > /sys/kernel/debug/ieee80211/phy0/wcn36xx/recal
```

It asks the firmware to re-apply `ENABLE_DYNAMIC_RA_START_RATE` without a scan.
Measured on a mifib-v12, the firmware accepts every request and the link does
not change — so it is **not** a substitute for the active scan above. It is
there so that anyone hitting a degraded link can test whether a config refresh
helps on their own chip and report back, and so nobody repeats the experiment.
The driver logs `recal poke, RA start rate N, update_cfg R` for each write.

A second diagnostic node dumps the firmware's statistics blocks. The driver
only ever asks for class A (the transmit rate), so this is the only way to see
what the other blocks contain:

```sh
# mask, or mask,station-index — hex, the offset shown is from the start of the
# response including the 16-byte header
echo 0x4 > /sys/kernel/debug/ieee80211/phy0/wcn36xx/stats
dmesg | grep "wcn36xx stats"
```

The masks are `0x1` summary, `0x2` class A, `0x4` class B, `0x8` class C,
`0x10` class D and `0x20` per-station. All of them return data. Class B and
class D never change, in any condition, so they carry no counters at all.

Two fields in the summary block are worth knowing about:

- **offset 72** counts beacons **received** from the serving access point, at
  its beacon interval. It stops advancing if the station is not associated, so
  on a unit running only as an access point it tells you nothing.
- **offset 108** follows the unit's own transmissions: it advances on an idle
  access point with no clients, drops about 20x when the access point stops
  beaconing, and rises with traffic. That makes it the one usable liveness
  number, though it has not been checked against a real firmware hang.

Note that taking a single access-point interface down and up
(`ip link set <iface> down/up`) collapses the whole radio on this driver. Use
`wifi down; wifi up` instead.

---

## Bluetooth

**Q: Pairing fails.**
The controller's Secure Simple Pairing bit may have been cleared. Run:
```bash
bt-ssp-guard status
bt-ssp-guard repair
```

**Q: `br-connection-profile-unavailable`.**
That means the **profile** isn't available — not that authentication failed.
`bluetoothd` runs with `--compat` so the local SDP socket exists (needed by
`sdptool`/`rfcomm`).

---

## Packages & updates

**Q: `apk update` says `UNTRUSTED signature`.**
Your device's embedded signing key is stale. The `apk-key-refresh` boot service
re-fetches the current key from a stable URL; if it hasn't run yet:
```bash
/etc/init.d/apk-key-refresh restart
```
See the feed setup in [Custom Packages](Custom-Packages).

**Q: I installed a package but it disappears after a sysupgrade.**
A **config-preserving** sysupgrade keeps the overlay (where packages live). A
**factory-clean** upgrade (`sysupgrade -n`) wipes it. Install packages you want to
keep into the overlay, or rebuild the image.

---

## Upgrading & the overlay trap

**Q: I updated a kernel module by hand, but the old one still runs.**
**Overlay shadowing.** A file you copied into `/overlay/...` keeps *shadowing* the
newer file from the firmware image, even after a sysupgrade. To refresh a
shadowed file, **overwrite it from `/rom`** — do **not** `rm` it (removing it
creates an overlayfs "whiteout" that *hides* the new image file entirely).

```bash
# find shadowed files
find /overlay -name '*.ko'
# refresh one from the read-only image
cp /rom/lib/modules/$(uname -r)/<path>.ko /lib/modules/$(uname -r)/<path>.ko
```

**Q: Does a sysupgrade change the modem/Wi-Fi firmware?**
No. That firmware lives on separate partitions and is untouched. Always hash the
modem firmware before blaming a change on a "firmware update".

---

## Modem

**Q: The modem stopped attaching but the AP is fine.**
A "zombie" bearer. Try:
```bash
mmcli -L
/etc/init.d/modemmanager restart
```
If it persists, a reboot clears the deeper variant.

**Q: I saw `Channel already open` or `at least a QMI port is required` in the log.**
Both are **benign transients** during modem re-open — not errors to act on.

**Q: Do I need to reboot after swapping the SIM?**
No. The `sim-hotplug` service detects the physical swap, re-announces the card to
the baseband, forces ModemManager to re-read it and brings the bearer back up —
about 15 s end to end, even for a different carrier. The old "reboot on carrier
change" behaviour has been removed.

**Q: I swapped the SIM but nothing happened.**
If the card was out for less than the modem's own removal debounce, the modem
still has the old card cached and UIM keeps answering "present", so there is
nothing for the AP to detect. Run:
```bash
/etc/init.d/sim-hotplug rescan
```
Check the service with `/etc/init.d/sim-hotplug status` and `logread -e sim-hotplug`.
If the card is in and the modem is registered but data is still down, the bearer
watchdog will eventually SSR and re-initialise UIM.

---

## Flashing & recovery

**Q: Can I flash boot/rootfs partitions by hand?**
**No** — not on a device that still has stock Android. You'll destroy the
partition table and your IMEI/calibration. Use the all-in-one flash script. See
[Flashing Your Device](Flashing-Your-Device).

**Q: The device won't boot.**
Re-enter EDL (short the test points if needed) and re-run the flash script in
**update** mode. `reboot-edl` / `reboot-bootloader` work from a running system.

**Q: What do the LEDs mean?**

| LED | Meaning |
| :--- | :--- |
| 🟢 Green (`green:wlan`) | Wi-Fi AP state / wireless activity |
| 🔵 Blue (`blue:wan`) | 4G registration, data bearer, internet activity |
| 🔴 Red (`red:power`) | Modem/subsystem health |

*(UZ801 swaps WLAN/WAN.)*

---

## Still stuck?

* Check the logs: `logread` (and `logread -f` to follow).
* The [main README](https://github.com/akbar-npj/msm8916-openwrt/blob/main/README.md)
  documents every feature and command.
* The deep-dive research lives under
  [`Docs/`](https://github.com/akbar-npj/msm8916-openwrt/tree/main/Docs).
