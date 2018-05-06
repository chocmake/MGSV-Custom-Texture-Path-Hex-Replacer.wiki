If the batch script states the modification was unsuccessful check a few things:

- **Note:** it's a known issue that if the FMDL model file was modified (or created via unpacking) within the same minute you use the batch script on it then the message will state the process has been unsuccessful even if it has been successful. This is due to the only minute-accurate Date Modified timestamp variable available to the command line, and the lack of error reporting from the hex editor used.
- Make sure the directory structure is correct, that the original FTEX was from the `Original` directory and the custom FTEX from the `Modded` directory.
- Check that the textures dropped in the script window were `.ftex`.
- Unicode characters in paths are unsupported. If the directory further up you happen to have placed the files within contains any Unicode characters the hex editor won't open the file properly. A number of command-line MGSV tools also lack Unicode path support.