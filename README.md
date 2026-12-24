# OpenWrt 25.12.7 Quectel 5G Packages for Netgear Nighthawk X4S R7800

Prebuilt `.apk` packages for the **Netgear Nighthawk X4S R7800** (`ipq806x/generic`, architecture `arm_cortex-a15_neon-vfpv4`) running **OpenWrt 25.12.7**, built using the official OpenWrt 25.12.7 SDK (`openwrt-sdk-25.12.7-ipq806x-generic_gcc-14.3.0_musl_eabi.Linux-x86_64.tar.zst`).

## Included Packages

| Package | Version | Arch | Upstream Repo & Commit | Description |
| --- | --- | --- | --- | --- |
| `quectel-5g-tools` | `1.12.0-r2` | `arm_cortex-a15_neon-vfpv4` | [`vjt/quectel-5g-tools`](https://github.com/vjt/quectel-5g-tools) (`87c597f` + MM `ignore-tty` uci-defaults) | CLI/TUI tools (`5g-info`, `5g-monitor`, `5g-lock`, `quectel-at`, `modem-debug`), `5g-watchdog`, `5g-led-bars`, Prometheus collectors |
| `luci-app-modemctl` | `1.1.0-r3` | `noarch` | [`vjt/luci-app-modemctl`](https://github.com/vjt/luci-app-modemctl) (`190dfbf`) | LuCI UI for SMS, SIM slots, TTL, band locking, and cell info/scan |
| `qfirehose` | `1.7.1-r6` | `arm_cortex-a15_neon-vfpv4` | [`ntbowen/luci-app-qfirehose`](https://github.com/ntbowen/luci-app-qfirehose) (`512f056`, `p7zip` dep dropped for 25.12) | Quectel EDL firmware flashing utility (v1.7.1 with `.zip` & Sahara fixes) |
| `luci-app-qfirehose` | `2.1.2-r1` | `noarch` | [`ntbowen/luci-app-qfirehose`](https://github.com/ntbowen/luci-app-qfirehose) (`512f056`) | LuCI web interface for QFirehose v1.7.1 (with EDL guard & `socat` modem info) |
| `adb` | `35.0.2-r2` | `arm_cortex-a15_neon-vfpv4` | [`vjt/openwrt-android-tools`](https://github.com/vjt/openwrt-android-tools) (`f24c199`) | Android Debug Bridge client with Quectel RM520N `bInterfaceNumber` USB patch |
| `fastboot` | `35.0.2-r2` | `arm_cortex-a15_neon-vfpv4` | [`vjt/openwrt-android-tools`](https://github.com/vjt/openwrt-android-tools) (`f24c199`) | Android fastboot client |
| `libbrotlicommon` | `1.1.0-r1` | `arm_cortex-a15_neon-vfpv4` | [`vjt/openwrt-android-tools`](https://github.com/vjt/openwrt-android-tools) (`f24c199`) | Brotli common library (required by `adb`/`fastboot`) |
| `libbrotlidec` | `1.1.0-r1` | `arm_cortex-a15_neon-vfpv4` | [`vjt/openwrt-android-tools`](https://github.com/vjt/openwrt-android-tools) (`f24c199`) | Brotli decoder library (required by `adb`/`fastboot`) |
| `libbrotlienc` | `1.1.0-r1` | `arm_cortex-a15_neon-vfpv4` | [`vjt/openwrt-android-tools`](https://github.com/vjt/openwrt-android-tools) (`f24c199`) | Brotli encoder library (required by `adb`/`fastboot`) |
| `libbrotli` | `1.1.0-r1` | `arm_cortex-a15_neon-vfpv4` | [`vjt/openwrt-android-tools`](https://github.com/vjt/openwrt-android-tools) (`f24c199`) | Brotli library meta-package |
| `brotli` | `1.1.0-r1` | `arm_cortex-a15_neon-vfpv4` | [`vjt/openwrt-android-tools`](https://github.com/vjt/openwrt-android-tools) (`f24c199`) | Brotli CLI utility |

## Installation on R7800 (OpenWrt 25.12.7)

Download directly on the router from the `packages/` directory at tag [`v25.12.7-r5`](https://github.com/tpahula/openwrt-r7800-quectel-5g-packages/tree/v25.12.7-r5/packages) and install with `apk add --allow-untrusted` (required because these locally built `.apk` packages are not signed with the official OpenWrt buildbot key; all runtime dependencies are fetched from the official OpenWrt 25.12.7 feeds):

```sh
BASE_URL="https://raw.githubusercontent.com/tpahula/openwrt-r7800-quectel-5g-packages/v25.12.7-r5/packages"
cd /tmp

# Core tools + LuCI UI
wget -q "$BASE_URL/quectel-5g-tools-1.12.0-r2.apk" "$BASE_URL/luci-app-modemctl-1.1.0-r3.apk"
apk update
apk add --allow-untrusted /tmp/quectel-5g-tools-1.12.0-r2.apk /tmp/luci-app-modemctl-1.1.0-r3.apk
```

### Optional Packages

**`qfirehose` + `luci-app-qfirehose`** (Quectel firmware flashing v1.7.1 + LuCI UI — use with caution):

```sh
wget -q "$BASE_URL/qfirehose-1.7.1-r6.apk" "$BASE_URL/luci-app-qfirehose-2.1.2-r1.apk"
apk add --allow-untrusted /tmp/qfirehose-1.7.1-r6.apk /tmp/luci-app-qfirehose-2.1.2-r1.apk
```

**`adb`** (and its `libbrotli*` dependencies):

```sh
wget -q \
  "$BASE_URL/libbrotlicommon-1.1.0-r1.apk" \
  "$BASE_URL/libbrotlidec-1.1.0-r1.apk" \
  "$BASE_URL/libbrotlienc-1.1.0-r1.apk" \
  "$BASE_URL/adb-35.0.2-r2.apk"
apk add --allow-untrusted \
  /tmp/libbrotlicommon-1.1.0-r1.apk \
  /tmp/libbrotlidec-1.1.0-r1.apk \
  /tmp/libbrotlienc-1.1.0-r1.apk \
  /tmp/adb-35.0.2-r2.apk
```

## Notes for Netgear R7800

- `quectel-5g-tools` (`1.12.0-r2+`) ships `/etc/uci-defaults/97-quectel-mm-ignore-tty`, which idempotently patches stock OpenWrt's `/etc/hotplug.d/tty/25-modemmanager-tty` to honour `/etc/modemmanager/ignore-tty`, cleans cached `ttyUSB0..3` events from `/var/run/modemmanager/events.cache`, and restarts ModemManager so `/dev/ttyUSB2` is freed for `5g-info` / `quectel-at` automatically without conflicting with the `modemmanager` package in `apk`.
- `95-5g-led-bars` checks `board_name` and exits cleanly on non-GL-X3000 boards, so your R7800 LED configuration is untouched. Leave `5g-led-bars` disabled unless you customize it for R7800 LEDs.
- Review `/etc/config/quectel` after installation to verify `option device` (default `/dev/ttyUSB2`) and `option bearer_iface` (default `wwan`) match your USB modem setup.
- Checksums for all packages are listed in [`packages/SHA256SUMS`](packages/SHA256SUMS).
