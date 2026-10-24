# HTTPS on the Web Admin

Every image serves LuCI over **both** HTTP and HTTPS from first boot. Nothing
has to be enabled and there is no redirect: `http://<device>/` keeps working
exactly as before, and `https://<device>/` works as well.

> Full detail: [`Docs/HTTPS.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/Docs/HTTPS.md).

## What ships

* `px5g-mbedtls` ships on every board via `DEFAULT_PACKAGES` — it generates the
  certificate **on the device** on first uhttpd start (unique per stick).
* uhttpd listens on `0.0.0.0:443` and `[::]:443`, with `redirect_https 0`
  (deliberate — a redirect would break plain-HTTP scripts, the recovery image
  and first-boot instructions).

The generated certificate is EC P-256, valid 397 days, `CN=<hostname>`. Because
it is self-signed, browsers warn once — that is expected.

## Turn on the redirect (optional)

```sh
uci set uhttpd.main.redirect_https='1'
uci commit uhttpd
/etc/init.d/uhttpd restart
```

> Trap: that value lives in `/etc/config/uhttpd` (the overlay), so a
> config-preserving `sysupgrade` keeps it. If HTTP unexpectedly stops working,
> check `uci get uhttpd.main.redirect_https` against `/rom/etc/config/uhttpd`.

## Use your own certificate

Drop the pair in `/etc/uhttpd.crt` / `/etc/uhttpd.key`, `chmod 600` the key,
restart uhttpd. A public CA cannot issue for a private IP, so on a LAN you
either use a local CA or accept the warning.
