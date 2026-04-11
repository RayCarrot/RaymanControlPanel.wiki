Starting with version 14.0 the Rayman Control Panel has an all new general mod loader for its games. This page will help describe how it works and how to create your own mods. Game patches created in the .gp format are still going to be supported moving forward, allowing full backwards compatibility.

## Using the mod loader

### Adding local mods

[[/images/mod_loader/install_from_file.png|Mouse over 'Install from file' button]]

Adding mods locally is done by clicking on 'Install from file' and choosing the mod to install. The selected mod can be in a supported archive format (`.zip`, `.7z`, `.rar`) or a legacy `.gp` game patch. You can also install a raw uncompressed mod from a folder by selecting the `metadata.jsonc` file.

*Note: Installing mods locally will not allow them to check for updates even if they are also uploaded on GameBanana.*

### Downloading mods

[[/images/mod_loader/download.png|The download page for mods]]

Mods which have been uploaded to GameBanana can be downloaded from the download page. Mods will be ordered from newest to oldest and show a version number if available. Clicking on a mod will show more details about it and allow it to be downloaded. Some mods may contain several files to download for alternative versions of the mod, though only downloads which contain valid mods for the Rayman Control Panel will be shown.

### GameBanana 1-click installation
The final way to install a mod is through the GameBanana website using the 1-click installation. Before doing so you must make sure the uri association with GameBanana 1-click installation is checked in the Rayman Control Panel settings.

[[/images/mod_loader/uri_setting.png|The settings for uri associations]]

One this is done you'll be able to install mods directly from the GameBanana website by clicking on the '1-click install' button. This will work if the Rayman Control Panel is either open or closed, although it will not work if the mod loader window is currently open for the game.

[[/images/mod_loader/one_click_install.png|The download options for a mod on GameBanana]]

### Mod priority
[[/images/mod_loader/reorder_mods.png|Reordering an installed mod]]

Installed mods can be reordered by drag-dropping them. Doing so will change their priority for if there are file conflicts. The higher up a mod is in the list, the higher priority it will have. By viewing the current file changes you can see from which mods each change comes from, and if it overrides changes from other mods.

[[/images/mod_loader/overriden_mods.png|Showing overridden mod changes]]

## Create mods
[[/images/mod_loader/create_mod.png|The mod creator]]

Creating a mod can be done either manually, or with the help of the `Mod Creator` in the Rayman Control Panel. Both options involve creating a new folder on your computer where the mod will reside. This folder must contain a `metadata.jsonc` file, which the mod creator can generate a template for, and a folder for each module.

[[/images/mod_loader/mod_structure.png|The file structure of a mod]]

### Metadata
The metadata file contains all the important information about the mod. It is highly recommended to use a text editor with JSON support to edit it, such as [VS Code](https://code.visualstudio.com/) or [Notepad++](https://notepad-plus-plus.org/). Because this is a .jsonc file instead of a normal .json file it allows comments to be added. Generating the metadata file with the mod creator will include comments for each of the fields, describing what they do.

Here is a list of all currently supported metadata fields and what they mean.

#### id
```json
"id": "e24c311a-10d0-41db-b529-5fe18b3554e7"
```
This is the unique identifier for this mod. It can be any text, but make sure it's not used by any other mod or else both can't be installed at the same time! The easiest way to avoid collisions is to use the already generated GUID as the id. If you however want to use a custom id then it is recommended naming it like this: `Game.Type.Name`. For example: `RaymanLegends.Costume.Raydoom`.

#### games
```json
"games": [
    "RaymanM_Win32",
    "RaymanArena_Win32"
]
```
These are the games within the Rayman Control Panel which this mod can be installed to. Each game is identified using the internal game id in the app. See [this list](Game-Ids) for an up to date list on all available ids.

#### format
```json
"format": 1
```
The format determines for which version of the Rayman Control Panel that the mod was made for, and thus which features it supports. New features may require a higher format version, but then that mod won't work on older versions of the Rayman Control Panel.

#### min_app_version
*Requires format version 1 or higher*
```json
"min_app_version": "14.3.0"
```
Optionally set a minimum version of the Rayman Control Panel which the mod requires to install.

#### name
```json
"name": "My mod name"
```
This is the mod name. Keep it short, but also clear what the mod does.

#### description
```json
"description": "My mod description"
```
Describe what your mod does in more detail here. Also include optional instructions here. You can specify a new line by typing `\n`.

#### author
```json
"author": "RayCarrot, Robin"
```
Write your name here. If there are multiple authors then separate them by a comma. For example: `User1, User2`.

#### website
```json
"website": ""
```
Optionally include a link to a website for the mod, such as a GitHub repo, a GameBanana page or forum thread.

#### version
```json
"version": "1.0.0"
```
The current version. It must be in the format of `Major.Minor.Revision` where each value is a number. This is used for update checks, so make sure to update this whenever you update the mod!

#### changelog
```json
"changelog": [
    {
        "version": "1.1.0",
        "date": "2023-11-15",
        "description": "- Add an amazing new feature\n- Fix a bug"
    },
    {
        "version": "1.0.0",
        "date": "2023-11-07",
        "description": "- Initial release"
    }
]
```
Optionally keep a changelog here for the different versions of your mod. The versions are in descending order, so start with the latest.

#### archives
```json
"archives": [
    {
        "id": "UBIART_IPK",
        "path": "GameData\\bundle_PC.ipk"
    }
]
```
If you want your mod to modify files within archives then those have to be specified here. The id is the internal archive type id Rayman Control Panel uses. See [this list](Archive-Ids) for an up to date list on all available ids.

If an archive specified does not exist when installing the mod then the files in it will be ignored. Because of this it is not recommended to create mods which add files in archives which the user might not have. For example, in Rayman Legends the `patch_PC.ipk` is not there by default and should as such not be assumed to exist for the user. Adding files to it will also conflict with how the Rayman Control Panel handles mod priorities, so it should be avoided.

#### dependencies
*Requires format version 1 or higher*
```json
"dependencies": [
    {
        "ids": [
            "RaymanOrigins.LoadlessOrigins.Steam",
            "RaymanOrigins.LoadlessOrigins.Uplay"
        ],
        "name": "Loadless Origins",
        "sort": 0,
        "source_id": "GameBanana",
        "source_data": {
            "mod_id": 618641,
            "file_id": null
        }
    },
    {
        "ids": [
            "86256503-f4cd-4724-acac-cc8e583cedf5"
        ],
        "name": "High Quality Videos",
        "sort": 0,
        "source_id": "GameBanana",
        "source_data": {
            "mod_id": 480156,
            "file_id": 1264336
        }
    }
]
```
Optionally you can list other mods as dependencies, making them automatically get installed together with this mod. This is useful if your mod relies on other mods to work.

Above is an example on how to define a dependency for the mods `Loadless Origins` and `High Quality Videos`. For the first one it has two possible versions, either of which can be used. The sorting is optionally used to define if it has to be ordered after or before the main mod, and should otherwise be kept at 0. Then the GameBanana mod ID has to be set in order for it to be automatically installed. You can get this ID from the mod page URL. For example the URL might be `https://gamebanana.com/mods/480156`, in which case `480156` is the ID. You can also optionally specify a file ID if it should default to downloading a specific mod file.

### Thumbnail
A thumbnail can be added to the mod by adding it as a file named `thumbnail.png`. The recommended image size is 128x128.

### Modules
[[/images/mod_loader/modules.png|Showing selecting modules]]

When adding files to your mod they must be added inside of a module folder. The way this mod loader works is by each mod being a collection of modules, each which modify the game in different ways. Each folder in your mod represents a module.

The file structure of each module is different, although usually they involve placing files in the same structure of the original game. For example, if you want a file to end up as `Data\Data.bin` in the game then you must create a `Data` folder and place the file, named `Data.bin`, inside of there. If a file will be placed inside of an archive then the archive file should be created as a folder. Just make sure its specified in the metadata first!

Example for Rayman Origins:

```
├───metadata.jsonc
├───thumbnail.png
└───files
    └── added_files
        └── GameData
            └── bundle_PC.ipk
                └── itf_cooked
                    └── pc
                        └── actor
                            └── playablecharacter
                                └── rayman
                                    └── animation
                                        ├── rayman_a1.tga.ckd
                                        └── rayman_a2.tga.ckd
```

The available modules are described below.

#### FILES
**Availability:** Every game which is installed with multiple files. It is thus not available to ROM-based games or games with only a single .exe file.

[[/images/mod_loader/files_module.png|The file structure for the files module]]

This is the most common module and is used to add, replace and remove files. Files which are set to be added or replaced are placed in the `added_files` folder, while files set to be removed are listed in the `removed_files.txt` file where each file path is on its own line.

#### DELTAS
**Availability:** Every game which supports the mod loader.

This module is used to patch existing files without replacing them. It is highly recommended to use this when making simple hex edits to files such as ROMs and executables. This allows multiple mods to it to be stacked, assuming they each modify different parts of the file. If the file doesn't have a fixed size and is expected to change, then using delta patches is not recommended. This is because the offset the delta patch tries to modify might get shifted around then.

Delta patches are created in the `Patch Creator` by clicking on 'Create delta file'. This will create a delta patch file from the original, unmodified, file and the new, modified, version of the file. The delta file created will only work with the Rayman Control Panel and does not use an existing delta patch format other tools may rely on.

If the game you're creating the mod for only consists of a single file, such as a ROM-based game or one with only a single .exe file, then the delta file should be named `game.delta`.

#### UBIART-LOC
**Availability:** Rayman Origins and Rayman Legends.

This module allows you to add or replace strings in the game's localization. It is recommended using this module if you want to edit the text in the game since it then allows multiple text mods to be stacked.

Each language you want to modify is specified by a .txt file with its language code as the name. Inside each file each line represents a string you want to change. You write it like this: `id=text`.

For example, say you want to modify the text "New game" in the main menu. The first step is to find the id for it. If you go the `Utilities` page in the Rayman Control Panel you can convert the game's localization file to a JSON file. Reading that you'll find that the id is `4620`. You can then in your mod create a file named `en-US.txt` where you write `4620=My custom text`. Applying the mod will now replace the text "New game" with "My custom text" when playing in English.

You can view the available language codes and their corresponding values [here](UbiArt-Language-Codes).

Starting from version 14.4.0 you can now also modify the localized audio file names, which is useful when adding new strings to Rayman Origins. To do this, create a file named `audio.txt` and define the audio file names the same way as the strings, for example: `4480=MUR@4480.wav`. You can also optionally set the volume value by appending a vertical bar followed by the value, for example: `4480=MUR@4480.wav|-10`. If no volume value is specified then it will default to -10, which is what the majority of sounds use.

Starting from version 14.5.0 you can now specify linebreaks by using `\n`.

#### 30TH-DOS-MUSIC
**Availability:** Rayman 30th Anniversary Edition.

This module allows you to replace the MP3 audio tracks in the MS-DOS versions, automatically updating the boot save-states with the new audio track sizes. The modified MP3 files can be placed in one of the following 4 folders:
- rayman
- raykit
- rayfan
- ray60

The MP3 files should have their names formatted as `trackXX.mp3` where XX is the track number. So for example track 2 should be named `track02.mp3`. New tracks can be added, but it's important to not skip any track numbers then.

#### BAKESALE-RESOURCES
**Availability:** Rayman 30th Anniversary Edition.

This module allows you to replace individual files within sprite and sound resources. The folder structure should match that of the game, so for example if you want to replace the sprite `game_thumbnails\ps1.png` in the resource file `sprites\ui.sprite` in the archive `assets.pie` then the full path would be `assets.pie\sprites\ui.sprite\game_thumbnails\ps1.png`. Some files may not have names specified, in which case you can place them in a folder named `_unnamed` where the filename is the hash in hex, so for example `_unnamed\6D38A038.png`.

When replacing sprites the image dimensions have to be kept the same. For audio files the size can be changed freely.

### Publishing your mod
Once you're done creating your mod you simply have to compress its files to a supported archive format. Currently these formats are supported:
- .zip
- .7z
- .rar

### Dealing with legacy .gp patches
Prior to version 14.0 the Rayman Control Panel supported game patches in the form of `.gp` files. These files can still be added as mods in the new mod loader and work the same as before. However the tool to create new patches has been removed in favor of the new mod format. If you have an old patch you want to update then it is recommended using the `Mod Creator` to convert your patch into a mod. Then you can modify it and publish it as a mod.

### Publish to GameBanana
The recommended place to publish mods to is [GameBanana](https://gamebanana.com). Mods published here will automatically appear as downloadable mods in the Rayman Control Panel.

These are the following requirements for a mod published to GameBanana showing up in the Rayman Control Panel:
- It must be published as a mod.
- It must have at least one downloadable file which is a .zip, .7z or .rar file with a `metadata.jsonc` file inside of it.
- It must be published under the correct game.

Current these are the following games on GameBanana which are supported in the Rayman Control Panel. If a game you wish to publish a mod for is not supported in the Rayman Control Panel then please contact me, or open an issue, and I will add it:
- [Rayman 1](https://gamebanana.com/games/21305)
- [Rayman 30th Anniversary Edition](https://gamebanana.com/games/24267)
- [Rayman Advance](https://gamebanana.com/games/23876)
- [Rayman 2](https://gamebanana.com/games/6244)
- [Rayman 2 (Beta)](https://gamebanana.com/games/21335)
- [Rayman Arena](https://gamebanana.com/games/8592)
- [Rayman 3](https://gamebanana.com/games/6188)
- [Rayman Raving Rabbids](https://gamebanana.com/games/18586)
- [Rayman Origins](https://gamebanana.com/games/5986)
- [Rayman Legends](https://gamebanana.com/games/7400)
- [Rayman Jungle Run](https://gamebanana.com/games/19728)
- [Rayman Fiesta Run](https://gamebanana.com/games/19729)
- [Tonic Trouble](https://gamebanana.com/games/18937)
- [Tonic Trouble (GBC)](https://gamebanana.com/games/24154)
- [Rayman Redemption](https://gamebanana.com/games/20873)
- [Rayman (GBC)](https://gamebanana.com/games/23858)
- [Rayman 3 (GBA)](https://gamebanana.com/games/19456)
- [Rayman Raving Rabbids (GBA)](https://gamebanana.com/games/23880)

In order for your mod to be able to be updated through the Rayman Control Panel you must specify a version number on the GameBanana mod page. This version number should match the version in the mod metadata.
