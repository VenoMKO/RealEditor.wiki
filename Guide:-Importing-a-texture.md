## **This guide is outdated!**

Check these links:
* [Create a mod](https://github.com/VenoMKO/RealEditor/wiki/Create-a-mod)
* [Create a composite mod](https://github.com/VenoMKO/RealEditor/wiki/Create-a-composite-mod)
* [Installing composite mods](https://github.com/VenoMKO/TMM#tmm-tera-mod-manager)


***


### In this tutorial, I will show you how to mod textures using this elin costume as an example:

![](https://64.media.tumblr.com/64d496de3df3cd831a55a9809eb9a4e0/5f8db06f16e56dd0-f4/s1280x1920/170b189855839f4f69be0f99ef86bf52a5ba6bf7.jpg)

***

### This guide is for composite package mods. Some packages/objects are not composite and can be modded the old way. To check if your target is composite find and delete its package. If your model will remain visible in the game then you have to use this guide. If the model\texture disappeared than you can mod the package and save it as you did with UTHelper.

***

### Make sure you've saved a backup copy of `CompositePackageMapper.dat` located in the `Client\S1Game\CookedPC` folder. If anything goes wrong, you can repair your game by restoring this single file!!!

***

First, you need to find a source texture that you want to change. For example, this costume is stored inside of the `PC_Event_20A.gpk`. Let's open this package and see what's inside:

![](https://64.media.tumblr.com/1f9b8c1ac48018984aeb9e616c7bce52/07ed535824224d09-f7/s1280x1920/d0e3a6170838058e2eeb5e3fb2b1fb72e9290f60.jpg)


There are three folders: `Mat`, `Skel`, and `Tex`. `Mat` contains instances of a Material that is used with this costume. `Skel` folder stores Object Redirectors(aliases) to 3D models, and the `Tex` folder contains textures that are used by the Material of the 3D model. The list of the folders varies between different packages, so don't panic if your GPK has different folders.
After inspecting the textures, it's clear we need to change the `PC_Event_20A_Popori_F_diff`.

> If you can't find your texture, try to check **Object Redirectors**. They have a green arrow icon and work as an alias to an object, so your texture might be hidden behind one of these redirectors. Also, BHS tried to save all objects to correct folders(e.g., textures to Tex), some objects can be found in a wrong folder. So try looking at other folders too.

But there is a small problem. This package is not used by the game. You can even delete it(but absolutely shouldn't), and the game will keep working just fine. I'd like to think that BHS saved these packages just for modders, so we can easily find real textures and other stuff.

We need to find a real `PC_Event_20A_Popori_F_diff` texture that is used by the 3D model's material. To do that, click on the `Skel` folder. You should see 4 files inside: `PC_Event_20A_Popori_F_01_Dye_Skel`, `PC_Event_20A_Popori_F_01_Skel`, `PC_Event_20A_Popori_F_Bode_Skel`, and `PC_Event_20A_Skel`.

> If your package does not have models, most likely your real texture can be found by the texture object you've just found. Try to use it instead of a 3D mesh.

By the object's name, you can assume that __Dye_Skel_ is a dyeable costume, __Skel_ is a non-dyeable version. __Bone_Skel_ is a technical mesh used by the game to create a reference skeleton of the model. The fourth redirector is just some leftover.

Let's click on the `PC_Event_20A_Popori_F_01_Skel`.

![](https://64.media.tumblr.com/ba79c9ee75d893e9bf90c477398f18e5/4f8966e2d3e29b06-c8/s1280x1920/3b108adba7a79d2fabd5e93e0afd12db598e1e14.jpg)

You should see a **Source** button. This button will open a hidden composite package that contains this 3D model. If you don't have this button, check that your package is named correctly without any 'patched', 'mod' suffixes of prefixes. If you still don't see this button, scroll down to [**Find externals by Imports**](https://github.com/VenoMKO/RealEditor/wiki/Guide:-Importing-a-texture#find-externals-by-imports) section of this tutorial.

> Not all packages are composite. For example, `TexturedFonts.gpk` can be modded old-style. Just import a texture and save the package to `_CookedPC` folder. The easy way to check is to delete the package. If the texture/model you are trying to mod disappeared in the game than the deleted package is the one you want to mod. If the object is still then you need to find **Source** and mod it.

After you click the Source button, you should see a new window with all of the copied dependencies of this 3D model, including textures we want to change. Let's find the texture just to make sure this is the correct container:

![](https://64.media.tumblr.com/43f60611424726560136ff0b0fc948c7/17f55d0f01103792-10/s1280x1920/2cc814e49270bd4675d05ba295fb49f7c3a4a5fe.jpg)

Looks exactly like the texture from the `PC_Event_20A.gpk`, so we can extract this composite package and mod it. But before that, we should back up the original offset, size, and name of this package. To do that click **Edit** -> **Patch composite package map...**. You should see a small window with a filled-in package name. Press **Select**, and you should see various technical information regarding this composite package. Save this info if, in the future, you would like to disable this mod without restoring `CompositePackageMapper.dat`. After saving, you can close this window.

Click **File** -> **Save as...**. And save this package somewhere outside of the Tera folder. When saving, keep the original name. This will make the process a bit simpler. In this tutorial package name is `9dc1ecae_cb692f87_ea60`. We will need this exact name later. Now you open the package you've just saved and navigate to the 'PC_Event_20A_Popori_F_diff' texture. This is the source texture we can modify. Let's export it to a PNG format.

You can edit the PNG in any image editor. Just make sure your editor saves it as a 32-bit PNG(24-bit color + 8-bit alpha). If you are using GIMP, you should be ok. Photoshop tends to save masked PNGs, replacing transparent parts of the image with a Matte color. This is a problem for normal, specular, custom, and other composite textures. I don't know how to deal with it. I'll add DDS or TGA support later, so Photoshop users could use those formats instead.

When your texture is ready, press the **Import** button and select your PNG. You should see an import dialog. RE will setup everything to match your texture object, you can press **Import**.

When you are ready to save your changes, press **File** -> **Save as...**. Let's save this package as `MyMod.gpk` inside of the `CookedPC` folder.
Now open that modded package and check if your textures are showing correctly. If they do, click **Edit** -> **Patch composite package map...**. In the appeared window change, `MyMod` text in the **Composite package name** text field to `9dc1ecae_cb692f87_ea60`(this name was provided when you were extracting the composite package). If you enter it correctly **Select** button should become clickable. Press it. In the popped up window change:
* **Container Name** to `MyMod`
* **Offset** to `0`
* Press the **Get Size** button to update your modded GPK size.

![](https://64.media.tumblr.com/92423cd32668628973b07774042fb07e/75d926a9801a189f-89/s1280x1920/d98dbbf49a84c00effdc9704f89b11ae0ba69d90.jpg)

When everything is ready, click **Patch**. **If you update your package after this, you will also have to update the package size in this window again.**


## Your mod is ready. You can close Real Editor and start the game!



***
### Find externals by Imports
If you don't have a 'Source' button for some reason, you can try to find an object in the Imports table. To do that, click **Imports** folder and look for an item that matches your object's name. For this tutorial, it would look like this:

![](https://64.media.tumblr.com/52963a76c9c1c79991e50c5ad8938323/e556143a79d83aad-38/s1280x1920/38ec6d3712f93507296056ac4c45ecdafd060a95.jpg)

You can see this object is stored in the `Imports\9dc1ecae_cb692f87_ea60\Skel` folder. So you need to open a composite package named `9dc1ecae_cb692f87_ea60`. To do that press **File** -> **Open composite...**, enter the name `9dc1ecae_cb692f87_ea60` and press **Open**. Now you can continue the tutorial from where you've left.