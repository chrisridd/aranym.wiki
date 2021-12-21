The `[midi]` section allows the MIDI support to be configured:

| Name | Type | Default | Meaning |
|------|------|---------|---------|
| Type | string | "none" | Either "sequencer" to use `Sequencer` or anything else to use `File` |
| File | path | "" | Host path to a file to write all MIDI data into |
| Sequencer | path | "/dev/sequencer" | Host sequencer device name |
| Enabled | boolean | false | Set to `true` if MIDI emulation is enabled or `false` otherwise |
