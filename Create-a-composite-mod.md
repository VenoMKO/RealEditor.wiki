> This guide will help you to mod a resource in a composite package.
> WARNING! Not all resources work the same way they did in the 32-bit client. For example, now each costume has its own copy of a BaseBody texture, making it impossible to change BaseBody for all costumes at once.

> Before you begin, if you have composite mods installed, you may want to close RE and turn the mods off in the TMM.

### 1. Create a dump of composite packages
You don't need to repeat this step for every mod, but you may want to do this after Tera updates.

Before any modding, you need to create a list of all objects stored in composite packages. To do that, open any GPK file, and click **Edit** -> **Dump all composite objects**. This will create a huge text file, about 1.6Gb, that can be used to find all copies of an object/texture.

### 2. Get your object's name
Open a GPK that contains your resource/texture. Right-click the object you want to mod(e.g., `PC_Event_09_Popori_F_diff_beige`), and press **Search object duplicates...**.

![Screenshot1](https://64.media.tumblr.com/fa095918a12c78d9b1e4aa30df9b8a6e/834ec7f5cea55a33-be/s2048x3072/3560404c323dbf5735ea05fe0d8f59fa3588ca46.jpg)

### 3. Find all composite packages containing this object
In the opened window, click **Browse** and select the text file you created in the step [1. Create a dump of composite packages](https://github.com/VenoMKO/RealEditor/wiki/Create-a-composite-mod#1-create-a-dump-of-composite-packages). Then paste your object name in the **Object name** field and press **Search**. You should see **Found X items(s)** in the window's bottom-left corner after a short time. If RE couldn't find any objects, make sure the name is correct, and keep in mind that the search is case-sensitive. Don't worry if there are too many packages. You will be able to get rid of unused packages later.

![Screenshot2](https://64.media.tumblr.com/a4287a6a59dd7df3bb1248e7551c5661/df0a156f5ebd8606-7c/s1280x1920/cc0d16c0cc03757d485af5a83e93595a92da940e.jpg)

### 4. Bulk import
To import the texture, press the **Import...** button and select a custom image file you want to import. This step is optional. If you only want to extract all packages, you can skip this.

### 5. Select pacakges to extract
You may want to exclude some of the packages. To do that, uncheck packages you don't want to extract/modify. For example, I want to change female voices in the screenshot below. I unchecked all packages containing "Male" in the object path.

You can also inspect the search results by right-clicking a package/object and pressing **Show the object...**(If the ObjectDump.txt file from step #1 was made by RE v.1.31 or earlier this may not select a proper object after opening the package).

![Screenshot3](https://64.media.tumblr.com/4076af541a49b8ae6f06e2e618805d76/df0a156f5ebd8606-a4/s1280x1920/8859342c43e12f06f4fa2e9b6160ed04d931e01b.jpg)

### 6. Save all modded packages
Press **Extract** and select a folder outside of the Tera folder. This will extract all selected packages and import the texture from the previous step.

![Screenshot5](https://64.media.tumblr.com/4f35209613cd5b0aa2b38c8f3d637641/df0a156f5ebd8606-49/s1280x1920/40e860e0936325b70843d23bbb5de3931b0adf0a.jpg)

> If RE fails to extract some of the packages:
> * Close this window. Press **Window** -> **Settings** and click on **Update Cache** and **Update Mapping**

> or

> * Restart RE

### 7. Isolate a package with the real resource
> You can skip this step if you have only one GPK file in the previous step.

Now you need to find the package that affects the game. To do that, you will need [TMM](https://github.com/VenoMKO/TMM). In the TMM window, press **Add** and select all of the packages you've just extracted. Start the game to make sure the imported texture is visible.

* If it's visible: keep turning off GPKs in the TMM and restart the game until you find the package that affects your in-game object.

* If it's not visible: TBD

* If the game crashes: try to restore the *.dat file and turn on GPKs one by one.

After you've found the correct package, you can delete other packages and remove all added entries from the TMM.

### 8. Find the rest of the textures
If you need to change multiple textures, like diffuse, normal, and specular, you may want to check if the package you've found contains them. If it does, try to modify these resources and Add modded GPK to the TMM again. If not, then repeat steps 2 - 8 until you change all of the textures you want.

### 9. Create the mod. Combine GPKs to one file
Press **File** -> **Create a mod** and select all the composite packages after the step [8. Find the rest of the textures](https://github.com/VenoMKO/RealEditor/wiki/Create-a-composite-mod#8-remove-region-lock). In the appeared window, enter the mod name and author name and press **Create**. Warning! Pick a proper file name. To rename the GPK file, you would need to repeat this step!

**The resulting GPK file is the Mod. You can add it to the TMM or share it.**