If the batch script states the modification was unsuccessful check a few things:

**File related**
- The texture path might not actually be contained with the model file. This could be because the 'Original FTEX Path' entered was incorrect, or it's an unmatching model file, or even because the model file has already been modified by you earlier.
- Make sure the texture directory structure is correct, that the original FTEX path entered was from an un-modded directory with the same structure as the unpacked path, and the custom FTEX file is located within your desired location within an `Assets` directory (the script will make you aware of the latter).

**Program related** 
- Unicode characters in paths are unsupported. If the directory further up you happen to have placed the files within contains any Unicode characters the hex editor won't open the file properly. A number of command-line MGSV tools also lack Unicode path support.
- Confirm that you have a version of BobDoleOwndU's GzsTool higher than 0.5.2.4b (linked on the [script installation](Script-installation) page). Versions older than that lack the required hashing function which will cause errors.

**Script related**
- Check that both of the paths for the programs are in their same location as set when the batch script was initially configured. If you've moved the programs since you first set up the batch script you can re-download the batch script and configure the program paths again (until I update the script to check for this automatically).

**Game related**
- Keep in mind, as [noted](https://github.com/chocmake/MGSV-Custom-Texture-Path-Hex-Replacer#ground-zeroes) in the repository's Readme, that if trying to use the script with FMDL files from Ground Zeroes the game uses an incompatible method of writing textures to FMDL model files compared the one used by The Phantom Pain and this script. Instead you'll need to use [FMDL Studio](https://github.com/BobDoleOwndU/FMDL-Studio-v2/wiki) which includes support for Ground Zeroes FMDL custom texture path modification.