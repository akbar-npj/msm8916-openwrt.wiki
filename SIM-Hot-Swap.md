# SIM Hot-Swap

These dongles have **no AP-side SIM card-detect line**, and the baseband ships
with hot-swap **disabled**: it notices a *removal* but never an *insertion*.
So the AP has to pulse a `sim_hotplug` line to make the modem re-read the slot.

> Full detail: [`Docs/SIM_HOT_SWAP.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/Docs/SIM_HOT_SWAP.md).
> **Status: implemented and live-verified on HMUF02-V5 only.** Other boards are
> untested — see the doc for how to verify on your hardware.

## What it does

The `sim-hotplug` service watches the SIM over QMI/UIM and, when the card is
believed absent, pulses `sim_hotplug` so the baseband re-reads the slot. On
`absent → present` it waits for registration, forces ModemManager to re-read
the SIM (so a *different* carrier's IMSI/APN shows up), and brings the bearer
back up.

End to end on HMUF02-V5: **~15 s** for a ~4 s swap.

## Configuration

`/etc/config/sim-hotplug`: `enabled` (1), `idle_interval` (60 s when
registered), `active_interval` (5 s while searching), `absent_interval` (6 s),
`pulse_ms` (300). Manual:

```sh
/etc/init.d/sim-hotplug rescan      # force one re-announce now
logread -e sim-hotplug
```

## Trap

A swap *shorter* than the modem's own removal debounce is invisible — the modem
keeps its cached card. If that happens with a different card, run
`/etc/init.d/sim-hotplug rescan`.
