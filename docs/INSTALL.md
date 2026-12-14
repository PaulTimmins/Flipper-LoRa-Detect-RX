# Install LoRa Detect

Install LoRa Detect from the Flipper Apps Catalog when available, or build with uFBT and copy `lora_detect_rx.fap` to `/ext/apps/Sub-GHz/` on the SD card. The app creates its data files on first run. The included MeshCore channel catalogue is unpacked automatically when the app starts. To override it, copy a custom `channels.bin` to `/ext/apps_data/lora_detect_rx/channels.bin`.

This is the receive-only catalog candidate. The experimental TX app has a different app ID and may coexist on the same Flipper.
