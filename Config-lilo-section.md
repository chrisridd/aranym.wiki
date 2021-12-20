Aranym can be configured to boot an m68k Linux image. Configure this in the `[lilo]` section:

| Name | Type | Default | Meaning |
|------|------|---------|---------|
| Kernel | path | (none) | Host path to a Linux kernel image (optionally gzipped) |
| Args | string | (none) | Kernel arguments |
| Ramdisk | path | (none) | Host path to a Ramdisk image (optionally gzipped) |
