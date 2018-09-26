![creating-the-texture-file](https://user-images.githubusercontent.com/34178938/39673774-e4cc65be-5185-11e8-8fb8-c06b4bda502a.png)

***

**Contents**

- [Converting and importing the texture](#converting-and-importing-the-texture)
- [Making the texture](#making-the-texture)
- [Exporting the texture](#exporting-the-texture)
- [Converting back to FTEX](#converting-back-to-ftex)

***

The meat and potatoes of any re-texture mod is obviously the actual re-texturing. For this guide I went for a straightforward color change for the supply box, turning it from green to white.

Something to keep in mind is the lighting of the game and reflectivity of the model's material affect how colors appear in-game. This particularly affects light colors/shades in albedo textures when viewed in-game where they can look blown-out/overexposed if made *too* light. If you experience this you may need to reduce the lightest parts of a texture's brightness to get a desired look.

> Tip: for more technical details about texture files in MGSV refer to [this external wiki page](http://metalgearmodding.wikia.com/wiki/Textures).

***

### Converting and importing the texture

1. Download and install [Nvidia's texture tools for Photoshop](https://developer.nvidia.com/nvidia-texture-tools-adobe-photoshop).
2. Convert the FTEX texture file we identified in the [earlier section](Re‐texturing-a-Supply-Box#identifying-the-model-and-texture-files), contained within the `Original` directory, to a usuable DDS file for Photoshop by dragging and dropping just the `.ftex` file onto FtexTool.exe. A `.dds` texture file will appear beside the `.ftex`.
![Conversion to DDS](https://user-images.githubusercontent.com/34178938/39673841-db5559fe-5186-11e8-80e6-71106d9bb420.gif)
3. Open the DDS file in Photoshop and in the Nvidia DDS Read Properties import window make sure the *Load MIP Maps* option is unchecked.
![dds import - read properties](https://user-images.githubusercontent.com/34178938/46054705-d3a1a080-c18b-11e8-9ee9-6673f907c6f9.png)
    - Note: some versions of Photoshop, such as Creative Cloud (CC), don't automatically display the DDS Read Properties window when opening texture files. To access the window in those versions instead first go to save any file as a DDS (see step 1 in the [following section](#exporting-the-texture)) then when the [Nvidia export options window](https://user-images.githubusercontent.com/34178938/46054990-2af44080-c18d-11e8-955c-91db492a74fd.png) appears click the *Read Config* button, which will open the same options window as seen above.

> Tip: if you notice when importing a texture that multiple sizes of the texture appear in the one image this means that the MIP maps are being loaded, which we don't want. See step 3 above for how to disable them being loaded at import.

***

### Making the texture

1. In Photoshop make the desired changes to the texture. It can be anything.
2. Save to a PSD during this for flexibility, that you save outside of the `Original`/`Modded` directories.

Original texture:

![texture-original](https://user-images.githubusercontent.com/34178938/39673877-53e3ecdc-5187-11e8-9773-47441ba7882d.png)

Modified texture:

![texture-modified](https://user-images.githubusercontent.com/34178938/39673879-56afd8d6-5187-11e8-9c29-9657f3d36faf.png)

Notice how relatively dark the 'white' is. As mentioned in the intro to this section this is because after the game has applied reflection data it actually appears lighter.

Keep in mind different textures are wrapped onto in-game models differently, so if the position of a particular graphic you want to add is important it can worthwhile experimenting with trial and error, or using something more advanced like [FMDL Studio](https://github.com/BobDoleOwndU/FMDL-Studio-v2/wiki) to import and observe the model and texture.

***

### Exporting the texture

1. In Photoshop save a copy of the file as a DDS (selecting 'DDS' as the format from the Save As drop-down) to the custom path we created in the previous section (in my case a directory named `SupplyBoxVariants`).
    - Choose a filename that's broad enough to describe the retexture so as to allow potential re-texture variants to use the same name (see note at the bottom).
3. The Nvidia DDS export options window will appear. Change the following options:

    - The first drop-down menu set to `DXT1          RGB   4 bpp | no alpha`
        - Note: if you happen to be modding a texture which uses an alpha channel (such as the normal map) instead use the following preset: `DXT5         ARGB   8 bpp | interpolated alpha`
    - In the *Image Options* button settings the *Compression Quality* set to `Highest`
    - In the *Sharpening* button settings the first input field under *Number of Times to Apply Sharpening per MIP Level* set to `0`.

![dds export - general](https://user-images.githubusercontent.com/34178938/39673959-5d32322a-5188-11e8-98b1-a8e103047df7.png)
![dds export - image options](https://user-images.githubusercontent.com/34178938/39673963-60fa09c8-5188-11e8-899a-35ac100e1f2a.png)
![dds export - sharpening settings](https://user-images.githubusercontent.com/34178938/39673965-63300e2c-5188-11e8-8141-4f679591b8ed.png)

Done!

> Note: it's pragmatic to pick a custom filename that can be re-used for any variant re-textures, so as to avoid having to re-edit the model file (which we'll get to in the next section) for each variant.
>
> Good example: `Assets\Mods\choc\SupplyBoxVariants\Retexture.dds`
> 
> Bad example: `Assets\Mods\choc\SupplyBoxVariants\White.dds`
>
> If `White` was used instead of something more generic the FMDL model file would need to be re-edited for each color variant like `Red`, etc. Keeping it generic means you only have to modify the model file a single time and it can be used for all potential re-texture variants.

***

### Converting back to FTEX

Only thing left to change with the texture is converting it back to a format the game recognizes.

1. Drag and drop the modded DDS file onto FtexTool.exe to convert from the DDS format back to an FTEX.
2. Delete the modded DDS file since we no longer need it, keeping the directory containing just the FTEX and FTEXS files that have been generated by FtexTool.

![Conversion to FTEX](https://user-images.githubusercontent.com/34178938/39673971-75346b7c-5188-11e8-92d6-4ccfca9dee88.gif)

Ready for the next section!

***

### Next

**[Tweaking the model file](Tweaking-the-model-file)** to point to our fancy new custom path.