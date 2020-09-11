**Modded textures become transparent/disappear in the game**
* Tera can't find your modded package, therefore, can't load all resources from it. Make sure you've put your modded GPK to the `CookedPC` folder, and its name matches the one you put in the **Container** text field of the Composite patcher window. **Container** text field must have no file extension(e.g., *.gpk)
* You may also want to check if your texture is completely transparent. In RE select your texture object and press a gray circle with a checkbox pattern. If the texture in the editor becomes transparent than you need to mod your texture so it will have some visible/opaque parts.


***


**Tera freezes**
* Open the **Composite patcher window**(**Edit**->**Patch composite package map**), enter the original package name (e.g., `9dc1ecae_ef80520c_5a`), and press **Select**. Check that the **Offset** text field is `0` and the **Size** value matches your GPK size(right-click on your GPK in the Explorer, press Properties, check the upper **Size** value).
* If the values are identical RE failed to create a valid GPK file or patch the mapper file. Contact me on Tumblr, and please, include your patched  CompositePackageMapper.dat and modded GPK file.


***


**Textures have black/white squares in the transparent parts after importing**
* Your image editor premultiplied transparency with color and overridden transparent parts of the image with a Matte color. Save your image as a non-premultiplied/unmasked image. The transparency must be stored as a separate 8-bit channel: RGB-24bit + Alpha-8bit.


***


**RE fails to start with an error: Failed to open Core.u**
* Make sure that file exists. It's stored in the `S1Game/CookedPC` folder.
* If the file exists, try to run RE with an administrator priveledges.

***

**You can contact me on Tumblr or Discord to get help**
* Please, include as many details as you can.
* [Tumblr](https://yupimods.tumblr.com/). Send me a DM or use the Ask box.
* Discord: Yupi#9153