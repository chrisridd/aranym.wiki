Aranym emulates up to two IDE devices, so there is an `[ide0]` section for the master device and an `[ide1]` section for the slave device.

| Name | Type | Default | Meaning |
|------|------|---------|---------|
| Present | boolean | (none) | Set to `true` if the device is present (or `path` is not empty) |
| IsCDROM | boolean | false | Set to `true` if this is a CDROM, `false` otherwise |
| ByteSwap | boolean | false | Set to `true` if each pair of bytes should be swapped (compatible with normal disk images), `false` otherwise (compatible with Falcon IDE drives) |
| ReadOnly | boolean | false | Set to `true` if the disk is read-only, `false` otherwise |
| Path | path | (none) | Host path to disk image |
| Cylinders | integer | (none) | Number of "cylinders" in disk image |
| Heads | integer | (none) | Number of "heads" in disk image |
| SectorsPerTrack | integer | (none) | Number of "sectors per track" in disk image |
| ModelName | string | "Master" or "Slave" | Name of the device |

The disk geometry (cylinders, heads, sectors per track) is set when Aranym or `fdisk` creates the disk image.