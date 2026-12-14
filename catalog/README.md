# SD channel catalogue

`app/files/channels.bin` is the bundled MeshCore channel lookup file. The app
unpacks it to its assets directory on first launch and reads at most one hash
bucket for a group text packet. A custom file at
`/ext/apps_data/lora_detect_rx/channels.bin` takes priority. Missing or bad
files leave Public and the manually configured hashtag channel available.

Source: [`meshcore-channels/channels-unique.json`](https://github.com/marcelverdult/meshcore-channels),
commit `a6b8f2f38fa6459d3a1160d519d00d8c51caad7d`, generated 2026-11-28.
The upstream JSON SHA-256 is
`9947bed03cb755bf57a9aa501264f5bff6b9e89236f51d819aa78e817526c98a`.
The catalogue is CC0-1.0. The generator adds `#pikachu-messages`,
`#tgmeshtest`, `#eastsidemesh`, `#michmesh`, and `#pikachu-monitor`, which
were absent from the snapshot but appear in the user's local channel list.
It omits `public`, which has its own app setting. The other screenshot channels
are already present in the source catalogue, including the distinct `#public`.

Regenerate from that exact snapshot with:

```sh
python3 tools/build_channel_catalog.py channels-unique.json app/files/channels.bin
```

Format v1: 8-byte `MCCAT001` magic, 32-bit little-endian entry count, 257
little-endian absolute bucket offsets, then records ordered by the one-byte
channel hash. Each record is name length (1 byte), 16-byte channel key, and
ASCII name. The hash is `SHA256(key)[0]`; hashtag keys are
`SHA256(name)[:16]`. The full file is about 79 KB, and the largest bucket in
this snapshot holds 23 entries. The on-device reader caps a bucket at 32
entries and 2 KB.
