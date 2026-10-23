# Bluetooth Pairing

Pairing on these sticks uses the WCNSS SMD Bluetooth. The one gotcha: the
controller's **Secure Simple Pairing (SSP)** enable bit lives in an NVM tag,
and if it was cleared the controller rejects pairing with `status 0x11`.

> Root-cause write-up: [`Docs/Bluetooth/HMU05_BLUETOOTH_PAIRING_ROOT_CAUSE.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/Docs/Bluetooth/HMU05_BLUETOOTH_PAIRING_ROOT_CAUSE.md).

## If pairing fails

```sh
bt-ssp-guard status        # shows whether SSP is enabled
bt-ssp-guard repair        # rewrites the NVM tag-6 LMP-feature bit and re-pairs
```

`repair` only works if the bit was missing — a genuine hardware fault shows a
different error.

## Services

* `bt-ssp-guard` — the SSP enable/repair tool (and a status check).
* `bt-spp` — an SPP server (default on) and on-demand client, bridged to a
  shell or TCP via uci.

`bluetoothd` runs with `--compat` (so the local SDP Unix socket exists for
`sdptool` / `rfcomm`). That is set by an init override.

## `br-connection-profile-unavailable`

That message means the **profile** is not available — not that authentication
failed. Make sure the service offering the profile is running.

## Trap: overlay shadowing

If `bluetoothd` behaves differently after a flash, an overlay file may be
shadowing the image's init script. Before flashing, remove any
`/overlay/upper/etc/init.d/bluetoothd` so the new one takes effect.
