# LoRa Detect

A receive-only LoRa activity and mesh packet viewer for the Flipper Zero's built-in CC1101. It detects nearby chirps, attempts MeshCore and Meshtastic packet decoding, displays signal level and recovered names or chat text, and logs packet details to the SD card. No external radio or custom firmware is required.

This repository contains the catalog candidate. The separate [LoRa Mesh TX](https://github.com/PaulTimmins/Flipper-LoRa-Detect) project contains experimental transmit features. This repository has no radio transmit implementation.

## Controls

- **Hold OK:** settings menu. Select channel, scan mode, logging, sound, decoding, backlight, and chat decoding options.
- **Up/Down:** scroll recent packets. Hold Up to toggle packet detail.
- **OK or Right:** wake the display.
- **Back:** exit.

Scanning and decoding are CPU intensive. The app keeps eight recent detections in RAM and can look up known MeshCore channel names and node adverts in SD indexes. Public and LongFast chat decoding is on by default; a custom MeshCore hashtag has no default and can be configured in Settings. Private text can be decrypted only if an appropriate local identity and the sender key are available. This receive-only app does not advertise itself, send ACKs, or transmit messages.

The packet screen starts with `MC` or `MT`, frequency, `W` (watch) or `S` (scan), and recording status. After a decode, the next line shows the chat channel, a private sender when the advert index resolves one, or the packet type. The rows below show text, advert names, routes, or other recovered details. A `?` after a private sender is a cache hint, not proof of identity. A direct message to another node remains encrypted; knowing a public key or scanning its QR code does not reveal the message key.

## Build

```sh
python3 -m pip install ufbt
cd app
ufbt
```

The app ID is `lora_detect_rx`; it can coexist with the TX app, whose ID is `lora_detect`. Logs and settings live under `/ext/apps_data/lora_detect_rx/`. A known-channel catalogue is bundled with the app and available automatically. To override it, place a custom `channels.bin` in the app data directory. The bundled file includes `#pikachu-messages` and other community channels. The app also supports a manually configured hashtag. Radio observations can include other people's data; review logs before sharing them.

Host regressions: `make -C tests check` (Python `numpy`, `scipy`, and `cryptography` required). The CI workflow builds against official firmware SDKs 1.4.3 and 1.5.1.

## Shared code

This repository is the source of truth for the receive detector, payload decoder, cryptography, channel and node indexes, log formatting, and keyboard modules. LoRa Mesh TX imports those exact source files through a pinned Git submodule. RX changes are tested here first, then the TX submodule is updated and its build and transmit tests are run. The two app entry points and UI menus are separate because only the TX app has transmit actions.

The CC1101 is observing LoRa through sampled amplitude transitions. It has no native LoRa demodulator, so recovery is tentative unless the packet CRC and, for supported encrypted channels, the MAC validate. Decoding can take several seconds, especially in Thorough mode.

## License

MIT. See [LICENSE](LICENSE).
