> This guide will help you to mod a resource in a composite package.
> WARNING! Not all resources work the same way they did in the 32-bit client. For example, now each costume has its own copy of a BaseBody texture, making it impossible to change BaseBody for all costumes at once.

> If you have composite mods installed you may want to turn off them in the TMM before you begin. Restart RE if necessary.

### 1. Create a dump of composite packages
You don't need to repeat this step for every mod, but you may want to do this after Tera updates.

Before any modding, you need to create a list of all objects stored in composite packages. To do that, open any GPK file, and click **Edit** -> **Dump all composite objects**. This will create a huge text file, about 1.6Gb, that can be used to find all copies of an object/texture.

### 2. Get your object's name
Open a GPK that contains your resource/texture. Right-click the object you want to mod(e.g., `PC_Event_09_Popori_F_diff_beige`), and press **Copy object name**.

![Screenshot1](https://64.media.tumblr.com/ff7d02e40b17526626dece718a1a8bf4/900ae2add1e2f394-0f/s2048x3072/0b84a0f2adb4b3afca583f11b719fa038e5345ee.jpg)

### 3. Find all composite packages containing this object
In the window's menu click **Edit** -> **Extract composite packages...***. In the opened window, click **Browse** and select the text file you created in step [#1](https://github.com/VenoMKO/RealEditor/wiki/Create-a-composite-mod#1-create-a-dump-of-composite-packages). Then paste your object name in the **Object name** field and press Search. After a short time, you should see **Found X items(s)** in the window's bottom left corner. If RE couldn't find any objects, make sure the name is correct, and keep in mind that the search is case-sensitive. Don't worry if there are too many packages. You will be able to get rid of unused packages later.

![Screenshot2](https://64.media.tumblr.com/60d07afeec47e86d1ec71ff8ab5dd06a/900ae2add1e2f394-5f/s2048x3072/cf4971de46d310e57607e7c370e6d077eb43d4f3.jpg)

### 4. Bulk import
To import the texture, press the **Import...** button and select a custom image file you want to import.

### 5. Save all modded packages
Press **Extract** and select a folder outside of the Tera folder. This will extract all found packages and import the texture from the previous step. Also, keep in mind that all extracted packages are **locked to your region**. You will make them region-free later.

### 6. Isolate a package with the real resource
Now you need to find the package that affects the game. To do that, you will need [TMM](https://github.com/VenoMKO/TMM). In the TMM window, press **Add** and select all of the packages you've just extracted. Start the game to make sure the imported texture is visible.

* If it's visible: keep turning of GPKs in the TMM and restart the game until you find the package that affects your in-game object.

* If it's not visible: TBD

After you've found the correct package, you can delete other packages and remove all added entries from the TMM.

### 7. Find the rest of the textures
If you need to change multiple textures, like diffuse, normal, and specular, you may want to check if the package you've found contains them. If it does, try to modify these resources and Add modded GPK to the TMM again. If not, then repeat steps 2-7 until you change all of the textures you want.

### 8. Remove region lock
Due to texture cache and different composite namings, you cant simply share GPKs between other regions. To disable region lock, you need to open each of the packages you've found and press **File** -> **Save as** and save the packages with the **Disable texture caching** checkbox turned ON. Naming differences are handled by the TMM automatically.

Warning! Not all mods can be region-free. Different regions may load completely different packages. The only way to check this is to install the mod.

![Scrrenshot3](https://64.media.tumblr.com/b5f924f9ab548416997b95b11e7b9852/bb1f424a5d09a2b4-d9/s2048x3072/18c5a1187361ec9e39c8ff3764e63764450f90ce.jpg)

### 9. Create the mod. Combine GPKs to one file
Press **File** -> **Create a mod** and select all the composite packages after step [#8](https://github.com/VenoMKO/RealEditor/wiki/Create-a-composite-mod#8-remove-region-lock). In the appeared window, enter the mod name and author name and press **Create**. Warning! Peek a proper file name. You won't be able to change it later! In order to rename the GPK you will need to repeat step #9!

**The resulting GPK file is the Mod. You can add it to the TMM or share it.**