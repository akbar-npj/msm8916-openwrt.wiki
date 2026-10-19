# Modem Stability

This is the flagship engineering work in the project, and it's worth explaining
in plain English — because it's not obvious, and it's the difference between a
device that dies every ~15 minutes and one that runs for days.

---

## The short version

These sticks contain **two computers**: the main CPU (running OpenWrt) and a
separate **baseband/modem processor** (running Qualcomm's closed firmware). The
baseband has a known defect: **after a warm restart, it can crash about 15
minutes (≈900 seconds) later.**

This project fixes that **from the OpenWrt side** — no change to the baseband
firmware itself. The fix runs automatically. You don't have to do anything.

---

## The long version (still plain English)

### What's a "baseband" and why is it separate?

The **baseband** (or "modem") is the chip that talks to the mobile network. It
runs its own operating system and its own software, completely separate from
OpenWrt. The main CPU can only talk to it over message channels and a shared
power-handshake line.

Because the baseband firmware is closed-source, this project treats it as a
**black box** — it can only be *observed* (through logs and memory dumps) and
*nudged* from the OpenWrt side.

### The ~15-minute bug

Through a long investigation, the failure was traced to an **identity check**
inside the modem's radio task:

1. On every modem boot, the radio task looks up a small identity marker — an NV
   (non-volatile) item called **`HiMI_OK`**.
2. It compares the marker to what it expects. On these OpenWrt devices the marker
   comes up **present but all-zero** — so the check doesn't match.
3. When it doesn't match, the task **waits** for something that never arrives. A
   watchdog eventually fires — and that's the crash, at **≈900 seconds**
   (15 minutes) of modem uptime.

This was proven by an A/B test: changing a single timeout constant in the modem
firmware moved the crash from ~900 s to ~360 s — proving this wait *is* the
deadline.

### The fix: `himi-ok-guard`

If the problem is a missing/zero identity marker, the fix is to **write the
correct marker back after every modem boot.**

That's exactly what **`himi-ok-guard`** does:

* It runs after **every** modem boot — cold boot *and* every restart.
* It writes the correct `HiMI_OK` value **only if the item currently reads
  all-zero** — it never overwrites real factory data.
* Once the marker is correct, the radio task's check passes, the wait never
  starts, and the ~900 s deadline **never arms.**

This is the **root-cause fix** and it ships enabled on the affected boards.

```bash
logread | grep -i himi-ok     # see the guard's activity
```

### The other guard: holding the A2 rail (`a2_pin`)

There's a second, separate modem failure mode. The AP and the modem coordinate
power through a handshake line called **A2** (a.k.a. AP2MDM). If the modem is
power-collapsed in the middle of that handshake, it can assert and crash
(a known crash site in the modem firmware).

Android avoids this by **keeping the A2 line held on** (so the modem isn't
collapsed at the wrong moment). This project does the same thing, in the
`qcom_bam_dmux` driver, via a device-tree flag called **`a2_pin`** — enabled on
the three boards that carry the same HiMI baseband line (HMUF02-V5, UZ801 and UF02).

> **Which boards?** The `a2_pin` hold applies to the HMUF02-V5, UZ801 and UF02
> boards (the HiMI-baseband line). The Wi-Fi/PMIC thermal maps are HMUF02-V5-only.
> The `himi-ok-guard` applies to the same affected "HiMI" boards.
>
> The HMU05 target was renamed **HMUF02-V5**; older images and documents still
> use the old name.

### The watchdog: `modem-bearer-watchdog`

As belt-and-braces, a watchdog daemon watches the modem and the data bearer:

* It performs a **pre-emptive subsystem restart** on a schedule, and
* It **recovers a "zombie" bearer / ModemManager** without needing a full reboot.

Combined with the guards above, this keeps the connection alive even if something
unexpected happens.

---

## What you might see

| Symptom | What it means |
| :--- | :--- |
| Device loses data for a few seconds, then recovers | A pre-emptive restart; normal |
| `logread \| grep himi-ok` shows writes after each boot | The guard is working |
| The modem stops attaching but the AP is fine | A "zombie" bearer — the watchdog should recover it; if not, see the [FAQ](FAQ-and-Troubleshooting) |

---

## The optional baseband patch (not shipped)

There is an alternative fix that edits the **baseband firmware binary** directly
to extend the wait from 900 s to ~24 days. It's a **deferral, not a root fix**,
and it requires re-signing the firmware — so it is **deliberately not shipped**
in this firmware.

If you prefer that approach, the trade-offs and the exact manual procedure are
documented (as a *guide*, with no ready-made code in the firmware) in:

* [`Docs/Modem Stability/HMU05_900S_FATAL_FIX_USER_GUIDE.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/Docs/Modem%20Stability/HMU05_900S_FATAL_FIX_USER_GUIDE.md)

---

## Going deeper

The full investigation — hundreds of experiments, memory dumps and firmware
disassembly — lives in the
[`Docs/Modem Stability/`](https://github.com/akbar-npj/msm8916-openwrt/tree/main/Docs/Modem%20Stability)
folder (start with its own `README`).

Next: **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)** →
