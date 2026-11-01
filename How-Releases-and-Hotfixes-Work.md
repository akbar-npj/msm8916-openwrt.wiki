# How Releases and Hotfixes Work

*Plain-English guide to how new code reaches your device — both the big firmware releases (r3 → r4) and the small package hotfixes.*

---

## Two ways to update a device

Think of the firmware as **the house** and packages as **the furniture**.

- A **firmware release** (r3 → r4) is a new house: the kernel, drivers, base system and default apps are rebuilt together and flashed as one image. It is big (~35 MB) and the device reboots into the new system.
- A **package hotfix** is a new piece of furniture: one app or script is rebuilt and dropped into the **package feed**. The device fetches just that package with `apk`, usually a few KB, and keeps running.

Most fixes are furniture. Only changes to the kernel, a driver, the boot/preinit scripts or the base filesystem need a new house.

---

## Part 1 — The firmware release cycle (r3 → r4)

### The version number

Every release has a name like **`25.12.6-r3`**:

- `25.12.6` — the OpenWrt base (changes only when upstream changes).
- `-r3` — **our** revision. Bump it for every release.

The file **`version`** in the repo is the single source of truth. CI, the firmware manifest and the build all read it, so you never edit the version in several places.

### The three branches

| Branch | What it is |
| :--- | :--- |
| `test/...` | Where work lands. |
| `staging-main` | Integration — `test` is merged in here. |
| `main` | Released. CI builds from here. |

`main` only moves forward by **fast-forward** from `staging-main`, so a release can never silently drop a commit.

### Cutting r4, step by step

1. **Bump the version** — `printf '25.12.6-r4\n' > version`.
2. **Write the notes** — edit `RELEASE_NOTES.md` (this becomes the release text).
3. **Bump package versions** — any package whose files changed gets a `PKG_RELEASE` bump, or the feed will not replace it.
4. **Check it locally** — `./build.sh guard`, then build one board.
5. **Promote** — commit on `test`, merge into `staging-main` (`--no-ff`), fast-forward `main`, and push.
6. **Let CI build it** — run `build-and-release.yml` on `main`.

### What CI does

The release job takes about **1.5 hours** and:

1. builds all **eight boards** from the same tree,
2. bundles the kernel modules (`kmods-*.tar.gz`),
3. writes **`firmware.json`** — a manifest listing, per board, the version, download URL, SHA-256 and minimum version,
4. publishes the package feed under `releases/25.12.6/` on the `gh-pages` branch,
5. attaches every image to a GitHub **release** tagged `v25.12.6-r4`.

### What your device sees

The **System → Firmware Upgrade** page reads `firmware.json`, compares the device's version with the manifest, and offers the download when the manifest is newer. It downloads, checks the SHA-256, flashes with `sysupgrade` (keeping your settings), reboots, and shows **Upgrade complete**.

> **One-time catch:** the upgrade *client* only exists from **r3** onward. A device on r1/r2 has no upgrade page, so it must be flashed to r3 by hand once. After that, every release updates itself.

---

## Part 2 — The package hotfix (one package, no reflash)

When the fix is inside a **package** — a LuCI app, a helper script, an LED monitor — you do not need a 35 MB firmware. You publish a new package into the feed, and devices pull it with `apk`.

### How to push one

1. Fix the package under `packages/<name>/`.
2. Bump `PKG_RELEASE` in its `Makefile` (for example `8` → `9`). **Without this the device sees the same version and does nothing.**
3. Commit and push to `main`.
4. Run the hotfix workflow:

   ```sh
   gh workflow run publish-package.yml --ref main -f package=<name>
   ```

   Add `-f bump=true` to let CI bump `PKG_RELEASE` for you.

### What CI does

1. Downloads the **already-published feed** for this base.
2. Builds **just that one package** against the **same toolchain and kernel** as the released firmware, so it stays ABI-compatible.
3. Copies the new `.apk` into the feed, **re-indexes the whole feed** (so no other package disappears), and **re-signs** it with the project's persistent key.
4. Publishes the updated `releases/25.12.6/` feed back to `gh-pages`.

### What your device does

```sh
apk update
apk upgrade <name>
```

For a **brand-new** package (one that is not installed yet), use `apk add <name>` instead.

The feed URL never changes, so no device needs a new repository line and no key needs re-trusting.

### Why it is safe

- The signing key is the **same** one the device already trusts. A random key would make every device reject the index with `UNTRUSTED signature`.
- The workflow restores the full feed before indexing, so `apk search` still finds every package.
- It rebuilds against the released kernel, so kernel modules stay compatible.

### What a hotfix cannot do

A hotfix only replaces **package files**. If the fix is in the kernel, a driver, a preinit hook, `base-files`, or anything baked into the image, it **must** ship as a firmware release. A hotfix that changes such a file will not reach devices.

---

## Which do I need?

| The change is in… | Use |
| :--- | :--- |
| a LuCI app, a script, an LED/battery helper | **package hotfix** |
| the kernel, a driver, boot/preinit, the base filesystem | **firmware release** |
| a new board, or a new app that must be in the image by default | **firmware release** |

---

## Quick glossary

| Word | Meaning |
| :--- | :--- |
| **Firmware / image** | The whole operating system written to the device. |
| **Package** | One app or file set installed on top of the firmware. |
| **Feed** | The web server that lists packages a device can install. |
| **Manifest (`firmware.json`)** | The list of firmware images with their versions and hashes. |
| **`apk`** | The package manager (install/upgrade packages). |
| **`sysupgrade`** | The tool that flashes a firmware image and reboots. |
| **Tag / release** | A named GitHub release holding the image files (`v25.12.6-r4`). |

---

*See also: [Build & Flashing Reference](Build-and-Flashing-Reference) · [Custom Packages](Custom-Packages) · the repo's [`Docs/RELEASING_FIRMWARE.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/Docs/RELEASING_FIRMWARE.md).*