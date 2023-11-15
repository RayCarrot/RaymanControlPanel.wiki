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

One this is done you'll be able to install mods directly from the GameBanana website by clicking on the '1-click install' button. This will work if the Rayman Control Panel is either open or closed, although it will not work if the Mod Loader window is currently open for the game.

[[/images/mod_loader/one_click_install.png|The download options for a mod on GameBanana]]

### Mod priority
[[/images/mod_loader/reorder_mods.png|Reordering an installed mod]]

Installed mods can be reordered by drag-dropping them. Doing so will change their priority for if there are file conflicts. The higher up a mod is in the list, the higher priority it will have. By viewing the current file changes you can see from which mods each change comes from, and if it overrides changes from other mods.

[[/images/mod_loader/overriden_mods.png|Showing overridden mod changes]]

## Create mods
*TODO: Write this section*

### Publishing your mod
Once you're done creating your mod you simply have to add its files to a supported archive format. Currently these formats are supported:
- .zip
- .7z
- .rar

### Dealing with legacy .gp patches
Prior to version 14.0 the Rayman Control Panel supported game patches in the form of `.gp` files. These files can still be added as mods in the new mod loader and work the same as before. However the tool to create new patches has been removed in favor of the new mod format. If you have an old patch you want to update then it is recommended using the `Mod Creator` to convert your patch into a mod. Then you can modify it and publish it as a mod.

### Public to GameBanana
*TODO: Write more to this section*

The recommended place to publish mods to is [GameBanana](https://gamebanana.com). Mods published here will automatically appear as downloadable mods in the Rayman Control Panel.

### Update your mod
*TODO: Write this section*

## Mod structure (advanced)
*TODO: Write this section*
