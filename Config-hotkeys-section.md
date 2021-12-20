The `[hotkeys]` section lets you define a number of host system "hotkeys" that perform some Aranym function. If they require any keyboard modifiers those modifiers must use the following conventions:

| Modifier key | Meaning |
|--------------|---------|
| LS | Left shift key |
| RS | Right shift key |
| LC | Left control key |
| RC | Right control key |
| LA | Left alt/option key |
| RA | Right alt/option key |
| LM | Left command/Windows key |
| RM | Right command/Windows key |

The actual settings are:

| Name | Type | Default (macOS) | Default (other) | Meaning |
|------|------|-----------------|-----------------|---------|
| Setup | key | LM+, | Pause | Open the preferences screen |
| Quit | key | LM+q | LS+Pause | Quit Aranym |
| Reboot | key | LM+r | LC+Pause | Simulate a warm reboot |
| ColdReboot | key | LS+LM+r | LS+LC+Pause | Simulate a cold reboot (power off, power on) |
| Ungrab | key | LM+Escape | LS+LC+LA+Escape | Release the mouse and keyboard grab |
| Debug | key | LM+d | LA+Pause | Invoke internal debugger |
| Screenshot | key | LM+s | PrintScreen | Take a screen snapshot |
| Fullscreen | key | LM+f | ScrollLock | Switch from window mode to fullscreen (and back) |
| Sound | key | RM+s | RA+s | Turn sound on/off |
