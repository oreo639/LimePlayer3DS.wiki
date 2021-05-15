LimePlayer3DS uses a config.json in order to load settings related to the application, located at `sdmc:/3ds/limeplayer3ds/config.json`. <br/>
(`sdmc:/` being the root of the sd card)

Here is the example:
``` json
{
        "Note": "You can find documentation on LimePlayer3DS's config.json at https://github.com/Oreo639/LimePlayer3DS/wiki/config.json",
        "settings": {
                "theme": 0,
                "WildMidiCFG": "/3ds/limeplayer3ds/8mbgmpat/timidity.cfg",
                "language": "sy"
        },
        "playlists": [
                {
                        "name": "Sinoh Tunes",
                        "file": [
                                "/GalacticGrunt.mid",
                                "/Lake.mid",
                                "/Elite_Four.mp3"
                        ]
                },
                {
                        "name": "Vapour Mus",
                        "file": "/vapour.wav"
                }
        ]
}
```


Lets go over the different options. <br/>
# settings
Inside `settings` there are three currently available options to configure.

### theme
Unimplemented.


### WildMidiCFG
Set location of wildmidi.cfg (or timidity.cfg). <br/>
WildMidi only supports GravisUltraSound patchsets, so sf2 files won't work. You can find some tested patchsets here (with some minor edits) <br/>
https://drive.google.com/drive/u/0/folders/13TPysjnGx7GEOt6QM0hKcbCeVMln2ijd

The patches included are:

+ Freepats, which is provided by many linux distros. <br/>
I just copied it from my voidlinux install. <br/>
It can be found here: <br/>
https://freepats.zenvoid.org/SoundSets/general-midi.html <br/>
Copyright: <br/>
This is licensed under GPLv2-or-later

+ eawpats: <br/>
https://www.doomworld.com/idgames/sounds/eawpats <br/>
Copyright: <br/>
Free for non-commercial use, however all content that can be released under the Public Domain is released under Public Domain. <br/>
By Eric A. Welsh <br/>
(Note: eawpats was previously mislabeled as dgguspat-mod)

+ 8mbgmpat is a modified version of 8mbgmpat with all files being set to lowercase (useful for those on *nix systems) <br/>
The original one can be found here: <br/>
https://www.doomworld.com/idgames/utils/sound_edit/8mbgmpat <br/>
Copyright: <br/>
This is licensed under `(C)Copyright 1997-2004, Rich ¥Weeds¥ Nagel - All rights reserved` <br/>
However, it may be redistributed as freeware.

Some that are not included, but are tested and compatible are:
+ https://doomworld.com/idgames/music/dgguspat <br/>
Copyright: <br/>
All content that can be released under the Public Domain (as in isn't copyrighted elsewhere) is released under Public Domain. <br/>
By Simon Howard "fraggle"


### language
Set which language you want to use. <br/>

Here is a list of all selectible languages.

You can use either their code in lowercase (ie: "jp") <br/>
or their number (ie: 1)
```
sy = 0,  ///< System Language
jp = 1,  ///< Japanese
en = 2,  ///< English
fr = 3,  ///< French
de = 4,  ///< German
it = 5,  ///< Italian
es = 6,  ///< Spanish
zh = 7,  ///< Simplified Chinese
ko = 8,  ///< Korean
nl = 9,  ///< Dutch
pt = 10, ///< Portugese
ru = 11, ///< Russian
tw = 12  ///< Traditional Chinese
```
Just put the number that corresponds with the language you want to select.

# playlists
Playlist support is unimplemented.

In the playlist section is an array of objects. Inside each object, you should can set the title of the object in the `name` section and then have either a string or an array of strings in the `file` section. 

The following represents an array of strings for the `file` section
```
"file": [
        "/GalacticGrunt.mid",
        "/Lake.mid",
        "/Elite_Four.mp3"
]
``` 
The following represents a string for the `file` section
```
"file": "/vapour.wav"
```
