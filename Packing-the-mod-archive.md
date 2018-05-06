![snakebite-1](https://user-images.githubusercontent.com/34178938/39674095-48387d14-518a-11e8-8580-db9947cab79f.png)

***

**Contents**

- [Generating the mod file using MakeBite](#generating-the-mod-file-using-makebite)
- [Installing SnakeBite mod manager](#installing-snakebite-mod-manager)
- [Mod installation](#mod-installation)

***

So we currently have everything ready to combine into a package for easy use and sharing! This is where we come to the popular and convenient SnakeBite mod manager.

![snakebite-2](https://user-images.githubusercontent.com/34178938/39674096-4c4c04e8-518a-11e8-9353-b9f76737d191.png)

SnakeBite comes with two primary programs when downloaded: MakeBite for packaging mods, and SnakeBite for managing and installing mods. Most players have come to expect new mods to be released this way by now, so below we'll start by generating our mod file with MakeBite, followed by installation with SnakeBite.

***

### Generating the mod file using MakeBite

1. Download and install [SnakeBite](https://www.nexusmods.com/metalgearsolidvtpp/mods/106/?tab=files) to a desired location (for this guide I'm using `C:\Modding\Tools`).
2. Open the makebite.exe from SnakeBite's install directory.
3. On the right half, under *Mod Files* click the '...' button, navigate to the `Modded` directory we made and click the *Select Folder* button. A list of all files we've modded will be auto filled in the pane below it.
4. On the left half, under *Mod Information* fill out the details for the mod that will be seen by users downloading the mod.
    - If you're planning on creating variant re-textures the *Name* should contain info about which variant it is (such as *White*, *Red*, etc).
    - The *MGSV Version* is whatever minimum version of the game the mod works with. In this guide's re-texture mod it works as low as `1.0.7.1` but it can also be kept on the default value.
5. When complete click the *Do it (build archive)* button in the bottom-right corner to select a location to save the generated MakeBite file to.

![MakeBite filled window](https://user-images.githubusercontent.com/34178938/39674123-98179798-518a-11e8-957f-5a2304e82e3c.png)

***

### Installing SnakeBite mod manager

We'll quickly setup and use the SnakeBite mod manager to add our mod to the game.

1. Launch SnakeBite.exe.
2. Click 'Next' to go to the screen where you can confirm where your MGSV: The Phantom Pain Steam install is located.
3. (Optional) Click 'Next' for the subsequent two screens to agree to create a backup of the original game files. This is so mods can be more easily uninstalled when liked.
    - Can take around 2-3GB of extra storage space and is an optional step.
4. Click *Done*.

***

### Mod installation

1. Once the setup is complete click *Mods* in the SnakeBite menu screen.
    ![mods menu item highlighted](https://user-images.githubusercontent.com/34178938/39674192-7cac8cb0-518b-11e8-808e-336abae61b59.png)
2. In the Mods list window on the left side click the *Install .MGSV Files* button and select our `.mgsv` file that was generated earlier using MakeBite.
3. Another window will pop-up with info about the mod file, click the *Continue Installation* button, and *OK* when prompted.
4. After it has installed you can either close the Mods list window and SnakeBite, or jump to the next section and launch the game to test it!

Congrats, it's all ready to test in-game 🎉.

***

### Next

**[Testing the mod in-game](Testing-the-mod-in‐game)** The fun part.