# Failsafe Mode

The dongles have no Ethernet port and no serial header, so if a bad config
takes the network down you need an out-of-band way in. Failsafe mode is that
way: a minimal **pre-init rescue shell** reachable over the USB gadget.

> Full detail: [`Docs/Failsafe/README.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/Docs/Failsafe/README.md).

## Entering failsafe

Press the **Restart button once** during the first **7 seconds** of boot — a
single short press is enough, it only has to land inside the window. The LED
fast-flashes (~12 Hz) once failsafe is active (red where present, else green,
else any LED).

If you have a UART console, press **`f`** then Enter during the same window.

## Reaching it

Failsafe brings up its own USB gadget, so the host gets:

* a CDC-NCM network interface at **`192.168.10.1/24`** (deliberately different
  from the normal `192.168.8.1` so a broken config cannot collide), and
* a CDC-ACM serial port (`/dev/ttyACM0`, 115200).

```sh
ssh root@192.168.10.1          # no password
# or: screen /dev/ttyACM0 115200
```

Give the host USB NIC an address in `192.168.10.0/24` (most desktops do this
automatically; otherwise `ip addr add 192.168.10.2/24 dev <nic>`).

## What to do inside

```sh
mount_root                       # make the overlay writable so edits persist
vi /etc/config/network           # repair the broken config
firstboot && reboot              # or wipe the overlay and start clean
```

`firstboot` only removes the overlay — the firmware (squashfs) is untouched.

## Factory reset (from a running system)

A **5-second hold** of the Restart button wipes the overlay and reboots
(short press does nothing). It never touches the modem firmware or NV.

## Status

Verified live on **HMUF02-V5**. UFI001B / UFI003 / UF02 / MF800B buttons are
declared but unverified; **UZ801** is wired active-low and its button flow is
not yet working — use the serial `f` key there.
