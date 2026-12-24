# Castle Crashers Vita magic fix

This is an unofficial test build of the cc-vita port. It fixes the character magic problem we saw on a Vita. The Red Knight's magic used to show several backgrounds at once. The updated build worked in our in-game test.

The startup menu still has some missing visuals. This build does not fully fix the menu.

## Download

Download [the 0.03 test VPK](cc-vita-0.03-share.vpk) to your PC. The [source patch](cc-vita-0.03.patch) is for developers who want to make the same code changes.

This download does not include Castle Crashers game files. You need your own PC copy of the game.

## If you already have cc-vita set up

1. Copy the VPK to your Vita using VitaShell USB or FTP.
2. Open the VPK in VitaShell and press Cross to install it.
3. If the port is already installed, install over it. Back up your saves first.
4. Open Castle Crashers and try the Red Knight's magic.

## First time setup

1. You need a Vita with HENkaku or Enso and VitaShell, plus your own Steam copy of Castle Crashers on a PC.
2. In Steam, right click the game. Pick Manage, then Browse local files. Copy the game folder to another place on your PC.
3. Use Castle Mod Tool to unpack the PAK files in data/game and data/levels. Keep the names of the resulting SWF files. Put them in folders named game and levels.
4. Copy synjUnicode_20.fnt and synjUnicode_20_0.dds from the game's fonts folder into a folder named fonts.
5. Follow the [cc-vita setup guide](https://github.com/unclejahjah/cc-vita#install) to make strings_en.txt and strings_help_en.txt from your own game. The guide also explains how to make the optional sound and music folders.
6. Use VitaShell to copy game, levels, fonts, and the two text files to ux0:data/CastleCrashers on the Vita. If you made sfx and music folders, copy those there too.
7. Copy the VPK to the Vita, open it in VitaShell, and press Cross to install it.
8. Launch the game. If it fails, look at ux0:data/CastleCrashers/log.txt for missing files.

## Credits

Based on [unclejahjah's cc-vita](https://github.com/unclejahjah/cc-vita), licensed under MIT. See LICENSE. Castle Crashers and its game assets belong to The Behemoth. No game assets are included here.

