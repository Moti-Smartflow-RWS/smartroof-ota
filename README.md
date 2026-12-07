# SmartRoof OTA

OTA firmware hosting for the **SmartRoof REV01** roof-valve controller
(ESP32-S3). This repository holds compiled binaries only - the firmware
source lives in the private `Moti-Smartflow-RWS/smartflow` repository.

It is public **because it has to be**: a unit on a roof fetches its update
with an anonymous HTTPS GET, and GitHub Pages, raw.githubusercontent and
release assets all require a token on a private repository - a token that
would then have to be compiled into the binary of every unit in the field.
A compiled `.bin` is published here; no source code is.

This is a NEW repository for SmartRoof. `esp32-ota`, `esp32-T-Relay` and
`esp32-technion-irrigation` belong to earlier, different systems - devices
running SmartRoof firmware never point at them.

## Layout

| Path | What it is |
|---|---|
| `version.json` | What the devices poll. The newest version and the URL of its binary. |
| `firmware_v<X.Y.Z>.bin` | The current firmware image. Exactly one at a time. |
| `old_firmware_versions/` | Previous images, kept with a timestamp so a rollback target always exists. |

## version.json

```json
{
  "version": "2.10.0",
  "url": "https://moti-smartflow-rws.github.io/smartroof-ota/firmware_v2.10.0.bin"
}
```

`version` is compared against the device's own `FIRMWARE_VERSION` from
`config.h`, major/minor/patch, with the `-rev01` board suffix stripped on
both sides. A device updates only when this file is strictly NEWER than
what it runs: equal versions and older versions are both ignored, so
publishing a downgrade here does not push one.

`"version": "0.0.0"` with an empty `url` is the parked state this
repository starts in - no device will ever act on it.

## Publishing a release

Never edit `version.json` or copy a `.bin` in by hand. From a checkout of
the firmware repository:

```bash
tools/push_ota.sh
```

It reads `FIRMWARE_VERSION` from `firmware/SmartRoof/config.h`, compiles,
archives the binary that is currently published, copies the new one in,
rewrites `version.json`, and pushes. Pushing here is what releases the
update to every unit in the field - there is no staging step.

## Before you publish

Flash the build to a unit over USB first and confirm it boots and the valve
works. `Update.end()` verifies the image before it switches slots, so a
truncated or corrupt download can never become the active firmware and the
previous slot stays intact - but a binary that is valid and boots while
being broken in its logic will install happily, and recovering a unit from
that needs a cable.
