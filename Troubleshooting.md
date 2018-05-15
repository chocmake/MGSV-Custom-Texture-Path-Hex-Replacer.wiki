If the batch script states the modification was unsuccessful check a few things:

- Whether the texture path was actually contained with the model file.
- The texture directory structure is correct. Make sure the original FTEX path entered was from an un-modded directory with the same structure as the unpacked path, and that the custom FTEX file is located within your desired location within an `Assets` directory (the script will make you aware of the latter).
- Unicode characters in paths are unsupported. If the directory further up you happen to have placed the files within contains any Unicode characters the hex editor won't open the file properly. A number of command-line MGSV tools also lack Unicode path support.