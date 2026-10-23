# Wi-Fi WPA3 (wcn36xx)

The on-board WCN36xx Wi-Fi supports **WPA3-SAE** (and the PMF/IGTK it needs is
already in the firmware). One small driver patch enables it; verified
end-to-end.

> See also the [FAQ → Wi-Fi](FAQ-and-Troubleshooting) for the STA+AP and SSID
> questions.

## Set WPA3

LuCI → **Network → Wireless → Edit → Wireless Security**, or via UCI:

```sh
uci set wireless.@wifi-iface[0].encryption='sae'
uci set wireless.@wifi-iface[0].key='your-passphrase'
uci commit wireless
wifi reload
```

WPA2 clients keep working alongside WPA3 ones. Set `encryption='psk2+ccmp'`
(or `sae-mixed` if your hostapd build offers it) if you need a transition mode.

## AP WPA3 and client (STA) WPA3

* **AP**: advertise WPA3, clients connect with `auth_alg=sae` + `mfp=true`,
  data flows.
* **STA**: an OpenWrt client can join a WPA3 network the same way.

## The one hard limit

Do **not** run a station and an AP at the same time on this radio. The WCNSS
firmware crashes if asked to do both (even on the same channel), which reboots
the AP and takes the modem down with it. The driver advertises an **AP-only**
interface combination so the tools refuse it up front. Use a second radio or a
wired uplink for the upstream link.

## Multi-SSID

Two AP interfaces on the one 2.4 GHz radio (e.g. main + guest) work.
