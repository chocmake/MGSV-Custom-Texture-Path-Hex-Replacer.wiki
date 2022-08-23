If the batch script states the modification was unsuccessful check a few things:

**Program related**
- Confirm that you have the latest version of [BobDoleOwndU's fork of GzsTool](https://github.com/BobDoleOwndU/GzsTool/releases/latest) and it was used for the batch script's initial setup. If you accidentally added Atvaark's version of GzsTool.exe instead it lacks the necessary hash function the script needs and will display `OL TO ZA G` beneath any entered texture paths, failing to modify the model.
    > Tip: if this error occurs just re-download the batch script to reset it and drag in BobDoleOwndU's version of GzsTool.exe instead for the initial script setup.
- Unicode characters in paths are unsupported. If the directory further up you happen to have placed the files within contains any Unicode characters the hex editor won't open the file properly. A number of command-line MGSV tools also lack Unicode path support.

**File related**
- Make sure none of the directory/file names for the custom FTEX path contain spaces (ie: anything inside the `Assets` directory). Remove spaces or use underscores instead. If spaces are used a hex output will still generate and the script report that it has modified the model but glitches will appear in-game.
- The texture path might not actually be contained with the model file. This could be because the 'Original FTEX Path' entered was incorrect, or it's an unmatching model file, or even because the model file has already been modified by you earlier.
- Make sure the texture directory structure is correct, that the original FTEX path entered was from an un-modded directory with the same structure as the unpacked path, and the custom FTEX file is located within your desired location within an `Assets` directory (the script will make you aware of the latter).

**Game related**
- Keep in mind, as [noted](https://github.com/chocmake/MGSV-Custom-Texture-Path-Hex-Replacer#ground-zeroes) in the repository's Readme, that if trying to use the script with FMDL files from Ground Zeroes the game uses an incompatible method of writing textures to FMDL model files compared the one used by The Phantom Pain and this script. Instead you'll need to use [FMDL Studio](https://github.com/BobDoleOwndU/FMDL-Studio-v2/wiki) which includes support for Ground Zeroes FMDL custom texture path modification.