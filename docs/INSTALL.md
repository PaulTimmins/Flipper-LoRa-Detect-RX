# Install LoRa Detect

Build with uFBT or install a release FAP compatible with your Flipper firmware. Copy `lora_detect_rx.fap` to `/ext/apps/Sub-GHz/` on the SD card. Optionally copy `catalog/channels.bin` to `/ext/apps_data/lora_detect_rx/channels.bin` for known MeshCore channel labels. The app creates its other data files on first run.

This is the receive-only catalog candidate. The experimental TX app has a different app ID and may coexist on the same Flipper.
