# Anvaya PZEM Firmware Binaries

Compiled `.bin` artifacts for the Anvaya PZEM 3-channel metering firmware.

This repository contains **release binaries only** — no source code. Source lives in the private [`neev_dev`](https://github.com/Re1ner15/neev_dev) repository under `firmware/pzem/Final/anvaya_pzem_firmware/`.

## Why a separate repo

The firmware is fetched over HTTPS by ESP32 devices in the field via the OTA receiver. That fetch carries no authentication credentials, so the binary URL must be publicly reachable. The source repo is private (it contains site-specific credentials), so binaries are released here instead.

## Verification

Each release attaches the `.bin` and lists its SHA-256 in the release notes. The OTA push tooling (`scripts/ota_push.sh` in `neev_dev`) re-computes the SHA on the operator side, includes it in the OTA command, and the device rejects the image if its computed SHA doesn't match.

## Releases

See the [releases](https://github.com/Re1ner15/anvaya-pzem-firmware-bins/releases) page.
