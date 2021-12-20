The `[video]` section lets you configure the video output.

| Name | Type | Default | Meaning |
|------|------|---------|---------|
| FullScreen | boolean | false | Start in full screen, or a window |
| BootColorDepth | integer | (none) | Color depth to boot into - 1, 2, 4, 8, or 16, or none to use NVRAM |
| VidelRefresh | integer | 2 | Screen refresh rate - 1 (50Hz), 2 (25Hz), etc |
| VidelMonitor | integer | (none) | Monitor type - 0 (VGA), 1 (TV), or none to use NVRAM monitor |
| SingleBlitComposing | boolean | false | Use chunky screen composing |
| SingleBlitRefresh | boolean | false | Use chunky screen refreshing |
| WindowPos | string | (none) | Window position in the form of "xxx,yyy" |
