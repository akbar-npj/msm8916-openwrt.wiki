# Battery & Charge Limit

Two boards carry a Li-ion pack: **mifib-v12** (4.2 V / 2150 mAh) and **mf800b**
(4.35 V / 2100 mAh). Everything battery-related ships in one package,
`luci-app-battery`, installed only on those two boards.

> Full detail: [`Docs/BATTERY.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/Docs/BATTERY.md).

## The LuCI page

**System → Battery** shows capacity, voltage, temperature, charge status and
health, the charge-limit state, and the current battery session (how long
you've been unplugged and what it cost). Apart from the charge-limit switches
it is read-only.

## Charge limit

Default policy: **stop charging at 85 %, resume at 80 %.** Li-ion cells age
fastest when held at full charge, and these sticks are usually plugged in for
weeks. The PM8916 linear charger has no "stop charging but keep the system
powered" bit upstream, so a patch adds one: writing `0` to `charge_enabled`
clears `CHG_EN` while `PSTG_EN` stays set, so the stick keeps running from
VBUS and the pack is merely **held**.

```sh
battery-ctl                  # live status + current policy
battery-ctl limit 90         # change the stop level
battery-ctl resume 85        # change the resume level
battery-ctl enable|disable   # turn the monitor on/off
```

Config: `/etc/config/battery` (`enabled`, `limit`, `resume`).

## Honest charge status

The fuel gauge reports `Charging` only when VBUS is present **and** charging is
enabled — a stick held at 85 % correctly shows `Not charging`.

## LEDs

`battery-led-monitor` drives `green:bat` / `red:bat`: green solid = present,
red solid = low, red blink = charging low, red fast blink = gauge unreadable,
both off = no battery.

## Note

Capacity is derived from voltage (the VM-BMS has no coulomb counter), so it
errs low under load and recovers when the pack rests. That is expected, not a
fault.
