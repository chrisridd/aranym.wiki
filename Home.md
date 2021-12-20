Welcome to the aranym wiki!

Aranym is configured using a text file. The Mac Aranym app will always read the configuration from `~/Aranym_Files/config` but if you want to start Aranym from the command-line you can choose a different location and filename.

## Config File Structure

The file is structured as a series of sections. A section finishes when the next section starts, all the way to the end of the file. A section has a title, and then a number of settings. You can have comments and blank lines. Titles and setting names are not case-sensitive. Or in other words...

```
[section-title]
setting1 = value1
setting2 = value2
# This following setting is very important so I'm reminding myself with a comment
setting3 = value3

setting4 = value4
...
```

Aranym's config sections are named as follows:

* [global](Config-global-section)
* [startup](Config-startup-section)
* [ikbd](Config-ikbd-section)
* [hotkeys](Config-hotkeys-section)
* [jit](Config-jit-section)
* [video](Config-video-section)
* [tos](Config-tos-section)
* [ide0-1](Config-ide-section)
* [partition0-7](Config-partition-section)
* [hostfs](Config-hostfs-section)
* [opengl](Config-opengl-section)
* [eth0-3](Config-eth-section)
* [lilo](Config-lilo-section)
* [midi](Config-midi-section)
* [cdroms](Config-cdroms-section)
* [autozoom](Config-autozoom-section)
* [infosmesa](Config-infosmesa-section)
* [parallel](Config-parallel-section)
* [serial](Config-serial-section)
* [natfeats](Config-natfeats-section)
* [nfvdi](Config-nfvdi-section)
* [audio](Config-audio-section)
* [joysticks](Config-joysticks-section)
* [userconf](Config-userconf-section)