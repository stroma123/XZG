# Design note: moving `dev/zb-update` work to the upstream ESP-IDF firmware

Status: notes for a possible future transition, nothing started. Branch: `dev/zb-update`. Written 2026-12-24.

## Situation

Upstream (`xyzroe/XZG`, `main` @ `03e8c05`, release `20261224`) replaced the Arduino/PlatformIO firmware with an
ESP-IDF rewrite (`feat!: ESP-IDF firmware replaces the Arduino/PlatformIO code`, `9760534`). Sources moved from
`src/*.cpp` to `main/*.c`, the web UI from `src/websrc/` to `websrc/`, and `lib/CCTools` is gone.

`dev/zb-update` cannot be merged or rebased: every file it touches was deleted upstream. The merge base is `f7e9ca8`.
Anything worth keeping has to be written again against the new code.

The comparison below comes from reading the upstream code on 2026-12-24. Nothing was built or tested on hardware.
Re-check against the current upstream before starting, since it changes fast.

To look at upstream again (this fork has no `upstream` remote configured):

```bash
git fetch https://github.com/xyzroe/XZG.git main:refs/remotes/upstream/main
git clone --depth 1 https://github.com/xyzroe/XZG-MT.git   # the browser flasher, see below
```

## How upstream flashes the radio now

The firmware no longer flashes the CC26xx itself. Flashing is done in the browser by XZG-MT
(`xyzroe/XZG-MT`, hosted at `mt.xyzroe.cc`):

- `main/mtproxy.c` proxies `GET /mt/*` to `http://mt.xyzroe.cc/*`. Nothing is stored on the device, so the gateway
  needs internet access for the page to load.
- `main/wsbridge.c` (WebSocket `/connect` to UART) and `main/mtbridge.c` (port 8765: `/sc`, `/gpio`, `/gl`) give
  XZG-MT the serial port and the RST/BSL lines.
- `main/radio_info.c` speaks TI BSL only to identify the chip. It has no erase, download or verify.
- XZG-MT accepts local `.bin` and `.hex` files and cloud images.

## Status of each change on this branch

| Change on `dev/zb-update` | Commit | Upstream status |
|---|---|---|
| WiFi password masking | `bf69fde` | **Open.** See item 1. |
| Self-hosted `marked.js` | `81edf50` | **Open.** See item 2. |
| Fallback AP joinable while STA retries | `bf69fde` | **Probably open**, needs a hardware test. See item 3. |
| BL_CONFIG guard (design only) | `bb624ba`, `docs/zb-bl-config-guard.md` | **Open**, belongs in XZG-MT. See item 4. |
| Board-aware firmware list (design only) | `docs/zb-bl-config-guard.md` | **Open**, belongs in XZG-MT. See item 5. |
| Zigbee firmware upgrade from an uploaded file | `0169714` | Replaced by XZG-MT (online only). See item 6. |
| Close the fallback AP when STA reconnects | `c056c91` | Solved: `wifi_off_task` in `main/wifi.c` stops the on-demand AP once an IP is back and no client is attached. The AP can also have a WPA2 password (`apPass`). |
| WiFi and MQTT reconnect hardening | `3de8a6d`, `0169714` | Solved: event-driven `esp_wifi_connect()`, IDF MQTT client reconnect timer. |
| Saved hostname in the DHCP request | `3f33a1c` | Solved by design: no `hostname` field, `systemCfg.deviceId` is set on the netif before the network starts. |
| LED active-low polarity | `0169714` | Solved: `ledModePlr` / `ledPwrPlr` per board. The ZG-806Z entry in `websrc/boards/boards.json` sets both to 0. |
| Scheme-less URL host parsing | `98c838c` | Not applicable: `getHostFromUrl` and the DNS probe no longer exist. |
| CC2652P2 model string, `enterBSL()` out of `begin()` | `c6f54ea` | Not applicable: `lib/CCTools` is gone. |
| Mutex-guarded SSE delivery | `0169714` | Not applicable: the web server was rewritten. |
| Role and baud detection from the firmware filename | `0169714` | Replaced by radio autodetect (`main/zb_autodetect.c`). |
| Cached radio info (`zbSaveinfo`) | `0169714` | Not checked. `zbRole` / `zbFw` config keys were dropped and `main/radio_info.c` has its own cache. Whether it still probes the radio at boot for router and thread roles is unknown. |

## What to re-implement, in order

### 1. WiFi password masking (small, this repo)

The network page still gets the real passwords: `API_PAGE_NETWORK` in `main/api.c` calls
`serializeNetworkConfigToJson`, which adds `wifiPass` and `apPass` in clear text.

Port the approach of `bf69fde`: send a `********` placeholder to the page, and on save only overwrite the stored
password when something other than the placeholder comes back. `serializeNetworkConfigToJson` (`main/config.c`) is
also used to store the config in NVS, so mask only on the page and export paths, never on the storage path. Check
`main/backup.c` for the config export.

### 2. Self-hosted `marked.js` (trivial, this repo)

`websrc/html/loader.html` loads `marked.min.js` from jsDelivr, so release notes do not render on an isolated network.
Add the file under `websrc/js/` and change the script tag. In `websrc/js/functions.js` one `marked.parse` call is
guarded with `typeof marked !== "undefined"`, the one for release descriptions is not. Check the LittleFS size budget.

### 3. Fallback AP stays joinable while STA retries (small, test first)

`wifi_event_handler` in `main/wifi.c` calls `esp_wifi_connect()` on every `WIFI_EVENT_STA_DISCONNECTED`, with no
back-off, also while the fallback AP is up. On the Arduino firmware the same pattern kept the radio scanning and
clients could not associate with the AP.

First reproduce it on hardware: configure a WiFi network that is not in range, wait for the fallback AP (60 s) and
try to join it. If it fails, port the fix from `bf69fde`: while the on-demand AP runs, stop the immediate reconnect
and probe for the configured network about every 30 s.

### 4. BL_CONFIG guard (medium, XZG-MT repo)

The full design and the hardware results are in `docs/zb-bl-config-guard.md`. The risk is unchanged: a generic
launchpad image flashed to a ZG-806Z (BSL on DIO8, `0xC5FE08C5`) locks the board out of BSL.

The hook moved to XZG-MT, `web-page/src/flasher.ts`. The CC26x2 path already reads the chip's secondary IEEE address
and patches it into the image before erase ("Secondary IEEE address will be preserved"). The guard is the same idea
for the 4 bytes at `flashSize - 88 + 0x30`: read from the chip, write into the image, refuse when the chip value is
blank or has BSL disabled. XZG-MT already has the full version of this for CC2674P10 (CCFG snapshot, CRC check,
refusal rules, see its `docs/devices.md`), which shows the maintainer accepts this kind of protection.

Open it as an issue on XZG-MT with the design note attached before writing code.

### 5. Board-aware firmware list (medium, XZG-MT repo)

Only offer `ZBPro_*` images to ZG-806Z and Sonoff ZB Bridge Pro. A usability fix, only useful after item 4. How
XZG-MT keys its manifest was not checked.

### 6. Offline radio flashing from an uploaded file (large, ask upstream first)

The feature of `0169714` would let a gateway on an isolated network flash its radio. In the new firmware this means
writing a TI BSL flasher in C. `main/radio_info.c` has the BSL transport for chip identification; erase, download
and CRC verify are missing. Upstream moved flashing out of the firmware on purpose, so ask the maintainer whether
they would take it before investing. If it is built, the BL_CONFIG guard from item 4 must be part of it.

## Suggested path

1. Items 1 and 2 as two small PRs to upstream.
2. Item 4 as an issue on XZG-MT, then a PR.
3. Item 3 only after it is reproduced on hardware.
4. Keep `dev/zb-update` as the working firmware for the ZG-806Z until item 4 is merged and released. Flashing that
   board with XZG-MT before then needs a `ZBPro_*` image or a hand-patched one.
