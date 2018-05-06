This section covers the comparative advantages of the custom texture path method utilized by the batch script vs the more commonly used PFTXS texture packing method.

The tl;dr version is this technique allows for mods to be smaller in filesize, can reduce texture redundancy, avoids the maximum texture size limit of PFTXS, makes subsequent re-textures slightly simpler, and as the name suggests offers a way to create custom texture paths so you can name and locate the textures whatever you like within `Assets`.

***

**Contents**

- [Filesize savings](#filesize-savings)
- [Advantages](#advantages)
- [Disadvantages](#disadvantages)
- [Other notes](#other-notes)

***

### Filesize savings

As an example of the filesize reduction possible using this method take this existing [re-texture mod](https://www.nexusmods.com/metalgearsolidvtpp/mods/631/) of the Battle Dress. The MakeBite file was originally fairly large at 39.2MB. With the custom texture path method it was possible to remove the need for duplicate textures and instead reference just three different textures across multiple model files and reduce the size to 23MB, a saving of 41%.

Additionally after re-exporting the texture in Photoshop using the settings recommended in the [mod creation guide](Creating-the-texture-file#exporting-the-texture) from this wiki the final MakeBite size could be futher reduced to a mere 6.64MB. A significant filesize reduction of 83% from the original.

***

### Advantages

- The final mod filesize becomes much smaller compared to textures packed within PFTXS files, due to only including the modified model file(s) and texture files and leaving out all the extraneous, un-modded files which bloat a mod's size and can cause mod conflicts of their own.
- Reduced redundancy. If multiple texture files contain the same image to be re-textured it can be referenced once rather than duplicating the same file multiple times.
- In some scenarios this method makes resolving mod conflicts easier due to the inclusion of only the affected files. See [Other notes](#other-notes) for caveats.
- Ability to use custom names of texture files and directories within `Assets`. This allows for custom organization of modded texture files.
    - Such custom naming is actually necessary for this method since if the texture paths remained unchanged the game would continue to load the original textures.
- After the initial model tweaks it's easier to make future modifications to the texture files since they don't need to be re-packed into a container format like PFTXS each time.
    - Editing the model file is a one-time per texture process that doesn't need to be repeated for any re-texture variants.
- Avoids PFTXS texture filesize limitations. Going over this limit can cause texture glitches in-game, and even crash the game.

***

### Disadvantages

- Requires locating an additional file: the model. In contrast the PFTXS method only requires the texture file(s) to be located.
    - *However* if [FMDL Studio](https://github.com/BobDoleOwndU/FMDL-Studio-v2/wiki) (the Unity-based, community-made Fox Engine model editor) is used to inspect the FMDL file instead it will automatically detect the texture paths in plaintext and additionally allows for entering custom paths, meaning only the model file would have to located.
- More steps involved initially, though less steps involved for subsequent texture modifications/variants compared to the PFTXS method.

***

### Other notes

- Certain textures in MGSV are standalone and are not contained originally within PFTXS files. For these it's possible to use the same original texture path for simpler mod creation.
    - For the purposes of the [re-texture guide](Re‐texturing-a-Supply-Box) in this wiki I decided to use a supply box texture as the basis, which despite happening to be a standalone texture I felt was more visually interesting for the guide. However it is textures which are normally contained within PFTXS files where this custom texture path method benefits the most.
- While some mod conflicts can be avoided using this method (see Advantages) if two mods for different re-textured objects use the custom texture path method and have tweaked the same model file the user would need to know the non-custom, original texture path in order to re-tweak the model file again to resolve the conflict.

    If the mod author notes what the original texture path is, or if their custom path uses a simple suffix to the original texture path like `_mod` this is a non-issue. Alternatively if the FMDL Studio model editor is used to inspect the FMDL it will also display the texture paths.

    In the case of mod conflicts using the PFTXS method the user still needs to know the location of the modded texture file(s) within the PFTXS to resolve the conflict, however given all the extraneous, un-modded files included in PFTXS it's not particularly straightforward for users to infer which files were modded unless the mod author discloses them.