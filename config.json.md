LimePlayer3DS uses a config.json in order to load settings related to the application, located at `sdmc:/3ds/limeplayer3ds/config.json`. <br/>
(`sdmc:/` being the root of the sd card)

Here is the example:
``` json
{
	"settings": {
		"theme": 0,
		"WildMidiCFG": "/3ds/limeplayer3ds/8mbgmpat/timidity.cfg",
		"lang": 0
	},
	"playlists": [
		{
			"name": "Playlist1",
			"file": "/music/Examplefile.mid"
		},
		{
			"name": "Playlist2",
			"file": "/music/Examplefile.mp3"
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
WildMidi only supports GravisUltraSound patchsets, so sf2 files won't work. You can find some working ones here (with some minor edits) <br/>
https://drive.google.com/drive/u/0/folders/13TPysjnGx7GEOt6QM0hKcbCeVMln2ijd

Dgguspat is a modified version of, what I believe to be dgguspat used by easyrpg. You can find the original one here: <br/>
https://doomworld.com/idgames/music/dgguspat <br/>
This is released under the Public Domain.


8mbgmpat is a modified version of 8mbgmpat with all files being set to lowercase (useful for those on *nix systems) <br/>
The original one can be found here: <br/>
https://www.doomworld.com/idgames/utils/sound_edit/8mbgmpat <br/>
This is licensed under `(C)Copyright 1997-2004, Rich ¥Weeds¥ Nagel - All rights reserved` <br/>
However, it may be redistributed as freeware.


The classic Freepats is provided for many linux distros. <br/>
I just copied it from my voidlinux install. <br/>
This is licensed under GPLv2-or-later <br/>
It can be found here: <br/>
https://freepats.zenvoid.org/SoundSets/general-midi.html

### lang
Set which language you want to use. <br/>

Here is a list of all selectible languages.

You can use either their code (ie: "jp") <br/>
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
Playlist support is unimplemented and is subject to change.