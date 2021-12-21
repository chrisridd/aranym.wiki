The `[audio]` section lets the audio subsystem be configured.

| Name | Type | Default | Meaning |
|------|------|---------|---------|
| Frequency | integer | 22050 | Frequency in Hz |
| Channels | integer | 2 | Set to either 1 (mono) or 2 (stereo) |
| Bits | integer | 16 | Bits per sample, either 8 or 16 |
| Samples | integer | 1024 | Audio buffer size (in samples)
| Enabled | boolean | true | Set to `true` if audio is enabled, `false` otherwise |