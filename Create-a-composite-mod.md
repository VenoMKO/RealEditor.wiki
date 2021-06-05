> This guide will help you to mod a resource in a composite package.
> WARNING! Not all resources work the same way they did in the 32-bit client. For example, each costume has its own copy of a BaseBody texture, making it impossible to change BaseBody for all costumes at once.

> Before you begin, if you have composite mods installed, you may want to close RE and turn the mods off in the TMM.

> **You can watch a video with all the following steps on YouTube:** [![YouTube video](https://64.media.tumblr.com/557f8d7946e81662a10069680f6f6b23/fdf50159a778fdbb-08/s2048x3072/f9c3b1eaa3fb0b00c12a81e7210a8b68e34f1ea3.jpg)](https://youtu.be/VWC2iVU--pc "YouTube video")



### A small diagram that shows how 32-bit and 64-bit Tera works:
Don't worry if the 64-bit part makes no sense to you. RE and TMM do all the heavy lifting for you. The bulk import feature(paragraph 2) will find all copies of textures and change them for you. TMM will handle regional differences, as long as you follow the guide.
[![Diagram](https://i.gyazo.com/8455f37a061d6b78c0c88baaf4a66c2d.jpg)](https://i.gyazo.com/81ffe6e7f946850bd1ec73c197d3d709.jpg)
> [Click to enlarge](https://i.gyazo.com/81ffe6e7f946850bd1ec73c197d3d709.jpg)


### 1. Create a dump of composite packages(ObjectDump.txt)
You don't need to repeat this step for every mod, but you may need to do this after Tera updates.

Before any modding, you need to create a list of all objects stored in composite packages. To do that, open any GPK file, and click **Edit** -> **Dump all composite objects**. This will create a huge text file, about 1.6Gb, that can be used to find all copies of an object/texture. Make sure you disable all TMM mods before you start, or the generated dump will include your mod files instead of Tera's original GPKs.

![Screenshot 1](https://64.media.tumblr.com/e2c9887cf6bdc4bbcb18cd4652b832ca/b6b7e76240fd6d74-6d/s2048x3072/7e4698c3a69fb216214b9a1aaaed774dae81f412.jpg)

### 2. Create a bulk import action
Open a GPK that contains your resource/texture([Costumes](https://github.com/VenoMKO/RealEditor/wiki/Costumes-and-their-GPK-files-%5BEN%5D), [Accessories](https://github.com/VenoMKO/RealEditor/wiki/Accessories-and-their-GPK-files-%5BEN%5D)). Right-click the object you want to edit(e.g., `PC_Event_29_F_A_diff`), and press **Bulk import...**. If you are doing this for the first time, you will see an open dialog asking for the `ObjectDump.txt`. Select the file from the first step of this guide.

![Screenshot 2](https://64.media.tumblr.com/ab1824079f6063687e76afc5c04059c3/b6b7e76240fd6d74-8a/s2048x3072/1725fc9f9b2bdbb02566d05adf754135a47b4861.jpg)

### 3. Configure the import action
Select the **Import** tab under the search results and press the **Browse** button. Next, select a file you want to import(texture, sound, binary data) and press **Add**.

![Screenshot 3](https://64.media.tumblr.com/a7e5f114e0216edb7985043279289243/b6b7e76240fd6d74-dc/s2048x3072/aebbd6fce48c4e83fa21990392b8dd9d5ba1e69a.jpg)

### 4. Adding more import actions (optional)
If you need to import more textures(e.g., `PC_Event_29_F_B_diff`, `PC_Event_29_F_norm`), return to the package window and repeat steps 2 and 3 with the object you need, but don't close the **Bulk Import** window.

![Screenshot 4](https://64.media.tumblr.com/cae062c172d11dfac5c26641beb5a174/b6b7e76240fd6d74-f8/s2048x3072/5685ea08cef093689da4f14ec6f3f0f47312d891.jpg)

### 5. Importing
If you have a lot of search results, you may want to enable the **Generate TFC** checkbox. This feature collects texture duplicates to a single TFC file to reduce mod file size. TMM v1.10 or greater is required to install mods with embedded TFC.
> **Important!** If you experience game crashes, try to disable **Generate TFC**.

Press the **Continue** button and select a folder to save modded GPKs to.

### 6. Create a mod. Combine all the stuff into a single GPK

![Screenshot 5](https://64.media.tumblr.com/ea61ba88a1c6ebd7303249505dd79d0d/b6b7e76240fd6d74-00/s2048x3072/47e5ad181fc4b6adc28761cab4ed8137a67e4adc.jpg)

Close the **Bulk Import** window and click **File** -> **Create a mod...**. In the dialog, select all your GPKs and TFCs from the previous step. Enter a human-readable name, author, and click **Save to...**. In the save dialog, enter the mod name.

**Important!** The filename must consist of only Latin letters and numbers(e.g., `MyMod.gpk` or `MyMod2021.gpk`). No spaces, punctuation, or special symbols are allowed!

**The resulting GPK file is the Mod. You can add it to the TMM or share it.** Feel free to delete all other GPKs and TFCs. 

***

### Troubleshooting

* **Error message on step number five**
* * Open the Errors.txt file in the output directory. It should contain more details.
* **Error: ffe86d35_38e4959c_eda5 - Failed to load\get the package!**
* * Open TMM and press **Restore original .dat**.
* * In any RE package window click **Window** -> **Settings**. Press **Rebuild Cache** and **Update Mappers**.
* * Now try again.
* **Empty search result**
* * Maybe your `ObjectDump.txt` is outdated, and you are trying to find an object from a new Tera update. Then, recreate the object dump and try again.
* * The object is not in the composite storage. Create an old-style mod.

More issues: [Troubleshooting](https://github.com/VenoMKO/RealEditor/wiki/Troubleshooting)