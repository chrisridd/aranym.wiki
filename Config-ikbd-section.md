The `[ikbd]` section lets you configure the IKBD emulation.

| Name | Type | Default | Meaning |
|------|------|---------|---------|
| WheelEiffel | boolean | false | Use Eiffel-compatible scancodes for mouse wheels if `true` or up/down cursor keys if `false`|
| AltGr | boolean | true | Set to `true` to send the same scancode as the Milan, or `false` to send the `Alt` scancode |
| MiddleButton | integer | ? | Set the middle button action to 0 (ignore), 1 (ungrab), 2 (setup), 3 (fullscreen), 4 (screenshot), 5 (Eiffel) |

References: [Eiffel Project](http://hardware.atari.org/disco/eiffel/index.htm)