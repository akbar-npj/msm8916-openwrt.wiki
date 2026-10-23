# Power Button

Only **mifib-v12** and **mf800b** have a power button (the PMIC `pm8941_pwrkey`).
The other five boards have no power key at all.

> Full detail: [`Docs/POWER_BUTTON.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/Docs/POWER_BUTTON.md).

## What each press does

| Press | Result |
| :-- | :-- |
| short press (≤ 2 s) | nothing — anti-accidental |
| **two** short presses within 800 ms | clean `sync; reboot` |
| hold ≥ 4 s, on battery | LED blinks 6×, then `poweroff` |
| hold ≥ 4 s, on VBUS | clean `sync; reboot` |
| hold ≥ ~10–15 s | the PMIC hard-resets on its own |

## Why a long press reboots when plugged in

A software power-off does not stay off while tethered: the PMIC re-applies
system power as soon as VBUS is present. Rather than racing the PMIC, the
handler checks every `/sys/class/power_supply/*/online` and does a clean reboot
when one reads `1`. On battery it powers off for real.

## How it works

The PMIC power key is a plain evdev device, not a GPIO key, so
`/sbin/pwrkey-monitor` (procd) decodes it and feeds `/etc/rc.button/power`
the same `ACTION`/`SEEN`/`BUTTON` environment a GPIO key would. Thresholds
(`SHORT_MAX`, `LONG_HOLD`, `DBL_WINDOW`) are constants at the top of that
script.
