# Penetr8 firmware

Firmware files for the Penetr8 radar. The device reads
`<board>/latest.json` here when you press **UPDATE > ONLINE**, and
installs the `-ota.bin` it names only if it is newer, made for the same
board, and matches the size and SHA-256 checksum in that file.

This repo is written by the publish script in the main Penetr8 repo.
Don't edit it by hand.

| Board | Latest | OTA file (Wi-Fi) | Full file (USB, flash at 0x0) |
|---|---|---|---|
| cyd-inv | v1.3.1 | [cyd-inv/penetr8-v1.3.1-cyd-inv-ota.bin](cyd-inv/penetr8-v1.3.1-cyd-inv-ota.bin) | [cyd-inv/penetr8-v1.3.1-cyd-inv-full.bin](cyd-inv/penetr8-v1.3.1-cyd-inv-full.bin) |
| cyd | v1.3.1 | [cyd/penetr8-v1.3.1-cyd-ota.bin](cyd/penetr8-v1.3.1-cyd-ota.bin) | [cyd/penetr8-v1.3.1-cyd-full.bin](cyd/penetr8-v1.3.1-cyd-full.bin) |
| cyd2usb | v1.3.1 | [cyd2usb/penetr8-v1.3.1-cyd2usb-ota.bin](cyd2usb/penetr8-v1.3.1-cyd2usb-ota.bin) | [cyd2usb/penetr8-v1.3.1-cyd2usb-full.bin](cyd2usb/penetr8-v1.3.1-cyd2usb-full.bin) |

`cyd` is the ESP32-2432S028R ("Cheap Yellow Display"). `cyd-inv` is for
CYDs whose screen shows inverted colours with `cyd` (for example
TPM408-2.8 panels). `cyd2usb` is for CYDs with an ST7789 screen.
