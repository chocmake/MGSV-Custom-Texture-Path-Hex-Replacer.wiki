![intro-main](https://user-images.githubusercontent.com/34178938/39673222-b54c8f8a-517b-11e8-87e4-1cf0cd1ed503.png)

This guide covers creating a re-texture mod for the supply drop box in *Metal Gear Solid V: The Phantom Pain* from start to finish using the lean and flexible custom texture path method, and assumes beginning from scratch with little to no prior MGSV modding knowledge.

The technique used in this guide is particularly of value to those already familiar with the PFTXS method of texture packing, as it has several advantages, including: smaller mod filesize, reduced redundancy, avoids the PFTXS texture filesize limit (which can lead to glitches and at worst game crashes), and makes subsequent re-texturing easier. If you happen to be familiar with some aspects already feel free to skim through them, checking out the relevant points.

For an expanded comparative list of advantages of this method to the more commonly used PFTXS packing see [this page](Comparison-to-PFTXS-packing) of this wiki, which includes a real example of an existing re-texture mod that was reduced in size by 41% using this method alone, and a further 42% using the texture export settings suggested in this guide.

> Note: for a more advanced implementation of this approach one can alternatively use [FMDL Studio](https://github.com/BobDoleOwndU/FMDL-Studio-v2/wiki), a Unity-based Fox Engine model editor made by members of the MGSV modding community. The primary benefit in comparison to the steps in this guide is the model editor's ability to automatically detect the original texture path(s) from a model file, saving the need to locate the texture path(s) separately (which is about the only drawback to doing this otherwise).

![intro-dive-in](https://user-images.githubusercontent.com/34178938/39673224-b99c217c-517b-11e8-8e66-c9f102b01f98.png)

***

**Contents**

- [Tools used](#tools-used)
- [Unpacking the data files](#unpacking-the-data-files)
    - [Identifying the model and texture files](#identifying-the-model-and-texture-files)
- [Working with directories](Working-with-Directories)
    - [The initial structure](Working-with-directories#the-initial-structure)
    - [Choosing a custom texture path](Working-with-Directories#choosing-a-custom-texture-path)
- [Creating the texture file](Creating-the-texture-file)
    - [Converting and importing the texture](Creating-the-texture-file#converting-and-importing-the-texture)
    - [Making the texture](Creating-the-texture-file#making-the-texture)
    - [Exporting the texture](Creating-the-texture-file#exporting-the-texture)
    - [Converting back to FTEX](Creating-the-texture-file#converting-back-to-ftex)
- [Tweaking the model file](Tweaking-the-model-file)
- [Packing the mod archive](Packing-the-mod-archive)
    - [Generating the mod file using MakeBite](Packing-the-mod-archive#generating-the-mod-file-using-makebite)
    - [Installing SnakeBite mod manager](Packing-the-mod-archive#installing-snakebite-mod-manager)
    - [Mod installation](Packing-the-mod-archive#mod-installation)
- [Testing the mod in‐game](Testing-the-mod-in‐game)
- [(Optional) Creating re-texture variants]((Optional)-Re‐texture-variants)
- [Credits and links](Credits)
***

## Tools used

First follow the [installation](Script-installation) page on the wiki, grab the batch script and set up the two required tools it uses, then continue by downloading the following:

- [FtexTool](https://github.com/Atvaark/FtexTool/releases)
    - Converts between FTEX texture files used by the game and DDS texture files openable in an image editor.
- [Nvidia's texture tools for Photoshop](https://developer.nvidia.com/nvidia-texture-tools-adobe-photoshop)
    - A DDS texture file export plugin.
    - A DDS exporter for GIMP is also available and can be used alternatively if necessary. Based on one modder's experience it produces texture filesizes considerably larger than the Nvidia exporter, though YMMV.
- [SnakeBite Mod Manager](https://www.nexusmods.com/metalgearsolidvtpp/mods/106/?tab=files)

Similar to the required programs of the batch script, unzip FtexTool to a more permanent location where you can keep such programs handy. For the simplification of this guide I placed all the programs within `C:\Modding\Tools\`, since the Windows' `Program Files` directory requires extra write permissions.

> Note: keep in mind both the MGSV tools and the hex editor lack support for Unicode characters in paths so place the tools in locations that don't contain Unicode characters. 

***

## Unpacking the data files

![unpacking-the-files](https://user-images.githubusercontent.com/34178938/39673237-0e6806da-517c-11e8-89f9-ee610a223829.png)

The first thing we'll need to do to actually see the files we want to mod is extract them from within the huge data files used by the game.

Find your install directory of the game. For me it happens to be `G:\Steam\steamapps\common\MGS_TPP\`. Within it open the `master` directory.

![prior to unpacking](https://user-images.githubusercontent.com/34178938/39673319-58cd4b8a-517d-11e8-8910-b04798aeff9e.png)

In this guide we only need to unpack `texture0.dat` and `chunk0.dat` since those are where the particular files we'll be using are located.

Broadly speaking raw FTEX texture files are located in the 'texture' DAT files (`texture0.dat`, etc) and 3D models and PFTXS texture containers within the 'chunk' DAT files (`chunk0.dat`, etc). These DAT files are located in the `master` directory of the game's install directory.

To unpack the files drag each of those two DAT files, one at a time, onto GzsTool.exe and a console window will appear and begin unpacking each file to a directory of essentially the same name (`chunk0_dat` and `texture0_dat`), located in the same place the original file was unpacked from. This can take some minutes to complete. When done the console window will close.

![unpacking with GzsTool](https://user-images.githubusercontent.com/34178938/39673332-85a81bee-517d-11e8-8fa8-a5b13a03a7f7.gif)

*Note: the above GIF is cut for brevity. Normally the time it takes to unpack is several minutes.*

Excellent! The initial modding step is complete. Next we'll locate the files we need.

***

### Identifying the model and texture files

For this guide we're after the supply box model and albedo (color) texture files. Thanks to pointers from the [MGSV modding Discord community](https://discord.gg/CJTgvzu) these were easy to locate, and can be found in the following locations within the newly unpacked DAT directories:

- The FPK that the model file is contained within:
    - `chunk0_dat\Assets\tpp\pack\collectible\common\col_common_tpp.fpk`
- The albedo FTEX texture and associated FTEXS files:
    - `texture0_dat\Assets\tpp\item\cbx\Pictures\cbx1_main0_def_c00_bsm.ftex`
    - `texture0_dat\Assets\tpp\item\cbx\Pictures\cbx1_main0_def_c00_bsm.1.ftexs`
    - `texture0_dat\Assets\tpp\item\cbx\Pictures\cbx1_main0_def_c00_bsm.2.ftexs`
    - `texture0_dat\Assets\tpp\item\cbx\Pictures\cbx1_main0_def_c00_bsm.3.ftexs`

For visual reference, within Windows this looks like:

![model file selected](https://user-images.githubusercontent.com/34178938/39673371-44a63350-517e-11e8-97e4-231ccd068bf0.png)

![texture files selected](https://user-images.githubusercontent.com/34178938/39673372-4bda8d38-517e-11e8-9f59-b1006d41c45d.png)

As you can see from the texture filenames the supply box is named after the cardboard box (`cbx...`), and has a `bsm` suffix denoting it's an albedo texture, though this wouldn't be obvious if we were trying to search for it without any clues.

For a helpful list of game file abbreviations for characters, items, weapons, etc, see [this page](http://metalgearmodding.wikia.com/wiki/Things_Codes) from the MGSV modding wiki. For narrowing down where a file you might be looking for is located see also [this page](http://metalgearmodding.wikia.com/wiki/MissionCodes) from the same wiki, which lists the identifying numbers the game uses for files related to a specific mission/side-op.

Often FTEX files will be packed within PFTXS files which require unpacking as well (using a tool like GzsTool), but in this case the textures happen to be standalone, saving an extra step for the purposes of this guide.

***

### **Next**

**[Working with directories](Working-with-directories)**

In the next section we'll create some new directories that we can then copy the above files above to. [Onward!](Working-with-directories)

***

### **Footnotes**

> Tip: occasionally files you're looking for will be located within the DAT files of the `0` and `1` subdirectories within `master`. These directories contain the game patches, including the DLC. Ideally you'd want all the DAT files within `master` unpacked so you can easily search through them but in this case we already knew the location of the necessary files.

> Tip: something to keep in mind about FTEX texture files contained within PFTXS files is frequently they're just references to the FTEX and not the entire texture, so searching for the filename separately within the texture DAT files is usually necessary in those cases to either find the full set of files or complete an incomplete set found in the PFTXS. You'll know when its the full texture set when all the associated `.ftexs` files are present (ie: `.1.ftexs`, `.2.ftexs` and `.3.ftexs`, though for very small textures it may be only the first two)

> Tip: sometimes locating the files you need for a particular re-texture can be tricky. It's common to find FPK files that share the same filename as the PFTXS that contains the desired FTEX textures (eg: `plparts_battledress.fpk` + `plparts_battledress.pftxs`) but it's not always as straightforward, and like modding in general there can be some trial and error involved.

> Tip: if you're having trouble finding the files for a particular model you want to re-texture you may need to refer to existing mods [from the Nexus](http://www.nexusmods.com/metalgearsolidvtpp/) or ask around places like the [Discord chat](https://discord.gg/CJTgvzu).

> Note: this guide focuses on modding an FMDL model file, as that's what the supply box uses to reference the texture path. However you may discover in some cases the model you're wanting to re-texture has the texture path instead referenced in a FV2 file. There isn't to my knowledge a handy list of which textures are like this so in such cases it's up to trial and error, though afaik fewer textures are referenced in FV2 than FMDL files. Both file types are supported by the process outlined in this guide.

> Note: while more advanced and comprehensive than the simple re-texturing covered in this guide the Unity-based [FMDL Studio](https://github.com/BobDoleOwndU/FMDL-Studio-v2/wiki) Fox Engine model editor can automatically detect the original texture path from any model file. Potentially in the future a standalone tool to detect texture paths might become available, should someone from the community decide to create it.