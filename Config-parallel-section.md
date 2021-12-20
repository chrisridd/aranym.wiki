The `[parallel]` section configures the Atari parallel port emulation:

| Name | Type | Default | Meaning |
|------|------|---------|---------|
| Type | string | "file" | Destination, either "x86", "parport", "pipe", or "file" |
| File | path | "stderr" | For "file", the file to send the data to or the keywords "stdout" or "stderr" |
| Parport | path | "/dev/parport0" | For "parport" the parallel port device to open |
| Program | string | "lpr -T 'ARAnyM output'" | For "pipe", the command to write the data to |
| Enabled | boolean | true | Set to `true` if the parallel port is enabled, or `false` otherwise |
| Timeout | integer | 10 | Number of seconds to wait for "pipe" activity before closing it |