The `[global]` section has many settings, some of which are only enabled on some hosts.

| Name | Type | Default | Meaning |
|------|------|---------|---------|
| FastRAM | integer | 0 | The size in MB (1024 * 1024 bytes) of Atari FastRAM (aka TT RAM) |
| FixedMemoryOffset | hex | dunno | dunno |
| Floppy | path | (none) | Host path to a floppy disk image |
| TOS | path | "ROM" | Host path to an Atari TOS image (set either this or `EmuTOS`) |
| EmuTOS | path | "emutos-aranym.img" | Host path to an EmuTOS image (set either this or `TOS`) |
| Bootstrap | path | "mintara.prg" | Atari program to run on startup? |
| BootstrapArgs | string | (none) | Arguments to pass to the `Bootstrap` Atari program |
| BootDrive | character | (none) | Atari boot drive letter |
| GMTime | boolean | false | Use GMT if `true` or the host's local time if `false` |
| EpsEnabled | boolean | false | If `true` then Aranym will check the number of CPU exceptions per second |
| EpsMax | integer | 20 | If `EPSEnabled` is `true` and this number of CPU exceptions is hit, Aranym will panic |
| SnapshotDir | path | "snapshots" | Host path to a directory where screenshots will be stored |
| SnapshotOlderFormat | boolean | true | Write older more compatible BMP files if `true` or modern BMP files if `false` |
