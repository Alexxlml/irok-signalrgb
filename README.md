# IROK MG75 Pro — SignalRGB plugin

Unofficial [SignalRGB](https://signalrgb.com) plugin that adds per-key RGB support for the **IROK MG75 Pro**, an 81-key 75% magnetic (Hall effect) keyboard.

![IROK MG75 Pro running a SignalRGB effect](images/mg75pro-real.jpg)

## Features

- All 81 keys, individually addressable, mapped to the real 75% layout
- Works with every SignalRGB effect (Canvas mode), plus Forced color and Shutdown color
- Colors are streamed to RAM only: nothing is written to the keyboard's flash, and unplugging it brings back your onboard profile
- Hardware brightness fixed at max, so SignalRGB's brightness slider controls everything
- Steady ~30 FPS with under 1 ms frame time
- Handles sleep/resume and hot-plugging: the keyboard goes dark on sleep and picks the effect back up after resume or reconnect

![SignalRGB Inspector](images/inspector.png)

## Installation

1. Download [`IROK_MG75_Pro.js`](IROK_MG75_Pro.js).
2. Copy it to `Documents\WhirlwindFX\Plugins`.
3. Restart SignalRGB.

Close the IROK web driver (hid.irok.cc) while SignalRGB is running: both talk to the same HID interface.

## Supported devices

| Device | VID | PID | Status |
|---|---|---|---|
| IROK MG75 Pro (81 keys) | `0x1CA5` | `0x0807` | ✅ Tested |
| IROK MG75 MAX / MG63 | `0x1CA5` | ? | Untested. Same web driver, so likely supported with their own PID and layout |

SignalRGB's device lookup reports VID `0x1CA5` as "Hasler Rail AG". The keyboard reuses that vendor ID; it really is an IROK device.

Own another IROK keyboard that uses hid.irok.cc? Open an issue with its PID (found in SignalRGB → Settings → Device Information) and a photo of the layout.

## Tested

- Every SignalRGB effect tried, plus Forced color and Shutdown color
- Sleep/resume: the keyboard turns black on sleep and resumes the effect once SignalRGB starts again after login
- Unplug/replug with SignalRGB running: the keyboard shows its onboard profile for a few seconds, then picks the effect back up

## Options

| Option | Description |
|---|---|
| Lighting Mode | `Canvas` follows the active effect; `Forced` uses a single color |
| Forced Color | Color used in Forced mode |
| Shutdown Color | Color the keyboard shows when SignalRGB closes |
| Max Update Rate (FPS) | Upper limit for updates sent to the keyboard (default 30) |

## Protocol

Reverse-engineered from WebHID captures of IROK's official web driver. HID interface: usage page `0xFFA0`, 64-byte output reports, report ID 0.

```
[0] 0x5C   [1] payload length   [2] command   [3] checksum   [4..] payload
```

| Command | Purpose |
|---|---|
| `0x00` | Status poll, sent continuously by the web driver (payload `70 FF FF`) |
| `0x18` | Lighting mode. Byte 43 = effect (`0x15` = per-key custom), bytes 42/44 = brightness/speed (0–4) |
| `0x2A` | Per-key colors: `0x01` followed by N × `[HID usage code, R, G, B]`, 6 packets per frame |
| `0x2A` + `01 FE FE FE FE` | End-of-block marker. Not needed for colors to apply; the plugin never sends it |

Keys are addressed by their standard HID usage code (Esc = `0x29`, Space = `0x2C`…). Fn uses `0x01`.

**Checksum:**

```
byte[3] = (0x5C + length + command + 0x35 + last payload byte) & 0xFF
```

Verified against 227 distinct packets captured from the official driver.

## Disclaimer

Not affiliated with IROK or WhirlwindFX. Use at your own risk. The plugin only sends the same commands the official driver does, and never writes to the keyboard's flash.

## License

[MIT](LICENSE)
