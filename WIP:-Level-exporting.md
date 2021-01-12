# Guide is not finished. The functionality is not released yet. Go away!

# Requirements
1. Unreal Engine 4.26 - [www.unrealengine.com](https://www.unrealengine.com/)
2. Real Editor v.1.70 or higher - [GitHub](https://github.com/VenoMKO/RealEditor/releases)
3. RE Helper plugin for Unreal Engine - [GitHub](https://github.com/VenoMKO/RE-Helper-Plugin)
4. Spt2Fbx for SpeedTree conversion - [GitHub](https://github.com/VenoMKO/Spt2Fbx)
> RE Helper was made for UE 4.26. If you want to use a different version of UE, you'll need to recompile the plugin.

# Find the level you want to export
The maps are stored in GMP packages in `S1Game\CookedPC\Art_Data\Maps\`. Some GMP names are not very obvious, so I made a list with the in-game names here: [Map names](https://github.com/VenoMKO/RealEditor/wiki/Map-names). Some old GMP names from the list do not exist in the 64-bit client but may be added in the future by BHS.

> Tip: You can open any GPK or GMP by its name. In any GPK or GMP window press **File** -> **Open by name...** and type the package name.

When you open a GMP, RE finds and selects the persistent level automatically. You can press **Preview** to check if the level is the one you are looking for. RE won't show you terrain, and there will be some missing textures or wrong colors, but this should be enough to recognize the level.

# Exporting

Press **Export**. You'll see a window with different settings. Select an empty destination folder and set up the desired options.
> The destination folder **must** be empty. Alternatively, check the **Override files** option.

### Actors:

Actors table contains a list of actor classes that RE can export. If you don't want to export some actors, uncheck their classes.

| Class | Description |
| --- | --- |
| Static Meshes | Static 3D objects. |
| Skeletal Meshes | 3D objects capable of vertex animations(RE can't export animations yet). |
| Interp Actors | Static Meshes with Interpolated animations(you will need to recreate these animations). |
| SpeedTrees | Trees and/or billboard leaves. |
| Prefabs | Premade actors. UE4 does not have this class. Thus, RE will build each prefab as an individual actor with multiple components. |
| Terrains | Actors representing soil/landscape. |
| Lights | Various lights |
| Emitters | RE can't export particle systems, but this option allows you to export emitter nodes with correct world transforms. |

### Options:

* General
* * Override files - allow RE to overwrite existing files in the destination folder.
* * Make all visible - remove Hidden flag from actors.
* * Split T3D - group actors from streamed levels to individual files.
* Materials
* * Export materials - create material lists for RE plugin.
* * Export textures - self-explanatory.
* Lights
* * Point lights scale - multiply Point Light's brightness by this value.
* * Spot lights scale - multiply Spot Light's brightness by this value.
* * Use inverse squared falloff - force UE4 to use physically based inverse squared distance falloff.
* * Force dynamic shadows - enable dynamic shadows for actors that have this option off.
* Terrains
* * Resample Terrain - scale-up terrains heightmap to match weightmaps resolution.
* * Split weightmaps - save weightmaps to individual files.
* Models
* * Export LODs - save static mesh LODs(you will need to configure LOD distances in UE4).
* * Export MLODs - save MLOD actors.
* * Export collisions - save convex collisions.
* * Export lightmap UVs - self-explanatory.

Press **Export** and wait for RE to complete. Any error will be saved to the `Errors.txt` file in the destination folder.

# Add RE Helper to your UE4 project

Open your UE4 project dir and copy the `REHelper` folder to the `Plugins` folder. If you don't have the `Plugins` folder, create one.
Now open your project in Unreal Editor, and you should see RE icon in the toolbar.
If you have a different version of UE4, you might need to recompile the plugin.

![Screenshot](https://64.media.tumblr.com/2c060e98b4bdd81772f09e013606e2cd/6fac65c3eb37f323-01/s500x750/9c284f66afbdcac657572e165afbde0d67d7b7d2.jpg)

# Import textures

1. Open the `Contents` folder in UE Content Browser. 
2. Open the `Textures` folder in your export folder in Explorer(e.g., `MyExportFolder\Textures`).
3. Drag the `S1Game` folder from `Textures` to UE Content Browser and wait till Unreal Editor completes the import operation.
4. Click on the RE Plugin icon and select **Fix textures...** menu. This will set the correct texture compression settings.

# Import skeletal meshes
> Skip this step if you don't have the `SkeletalMeshes` folder.

1. Open the `Contents` folder in UE Content Browser. 
2. Open the `SkeletalMeshes` folder in your export folder in Explorer(e.g., `MyExportFolder\SkeletalMeshes`).
3. Drag the `S1Game` folder from `SkeletalMeshes` to UE Content Browser.
4. In the Fbx Import Options window change these settings:
* * Mesh > Normal Import Method - **Import Normals and Tangents**
* * Material > Search Location - **Do Not Search**
* * Material > Material Import Method - **Do Not Create Material**
5. Press **Import All**.

# Import SpeedTrees
> Skip this step if you don't have the `SpeedTrees` folder.

Tera uses the dated SpeedTree format **SPT** v.4.X. UE4 does not support it, and it's impossible to convert it to a modern SpeedTree format. The only way is to build static meshes from SPTs. To do this, you will need my Spt2Fbx tool(Link in the requirements [Requirements](https://github.com/VenoMKO/RealEditor/wiki/WIP:-Level-exporting#requirements)). Alternatively, you can use SpeedTree CAD 4 with a paid license.

### Convert SPT to FBX
1. Open the `SpeedTrees` folder in your export folder in Explorer(e.g., `MyExportFolder\SpeedTrees`).
2. In another Explorer window, open the Spt2Fbx folder.
3. Drag the `S1Game` folder from `SpeedTrees` on to `Spt2Fbx.exe`.

### Import converted models to UE4
1. Open the `Contents` folder in UE Content Browser. 
2. Drag the `S1Game` folder from `SpeedTrees` to UE Content Browser.
3. In the Fbx Import Options window, change these settings:
* * Mesh > Generate Missing Collision - Disable.
* * Mesh > Normal Import Method - **Import Normals and Tangents**
* * Material > Search Location - **Do Not Search**
* * Material > Material Import Method - **Do Not Create Material**
5. Press **Import All**. Ignore error messages about unsupported SPT format.

# Import static meshes
> Skip this step if you don't have the `StaticMeshes` folder.

1. Open the `Contents` folder in UE Content Browser. 
2. Open the `StaticMeshes` folder in your export folder in Explorer(e.g., `MyExportFolder\StaticMeshes`).
3. Drag the `S1Game` folder from the `StaticMeshes` to UE Content Browser.
4. In the Fbx Import Options window change these settings:
* * Mesh > Generate Missing Collision - Disable.
* * Mesh > Vertex Color Import Option - **Replace**.
* * Mesh > One Convex Hull Per UCX - Enable.
* * Mesh > Import Mesh LODs - Enable, if you turned on LOD export in RE(off by default).
* * Mesh > Normal Import Method - **Import Normals and Tangents**
* * Material > Search Location - **Do Not Search**
* * Material > Material Import Method - **Do Not Create Material**
5. Press **Import All**.

# Materials
### Import materials
Click on the RE Plugin icon and select the **Import materials...** menu.
The plugin will create all material dummies with their parameters and material instances with the correct texture, vector, and scalar parameter overrides.

### Assign correct default materials to previously imported models
Click on the RE Plugin icon and select the **Set defaults...** menu.
RE Plugin will assign correct materials to the imported assets.

# Landscape aka Terrain
Terrain information is exported to a separate folder for each GMP file(e.g., `VK_4258`). Since one GMP can host multiple terrains, Real Editor saves each terrain into its own folder(e.g., `Terrain_7`):
1. `MyExportFolder\Terrains\VK_4258\Terrain_7\HeightMap.png` - heightmap used to create the geometry of the terrain named `Terrain_7` from the `VK_4258.gmp`.
2. `MyExportFolder\Terrains\VK_4258\Terrain_7\VisibilityMap.png` - visibility map for this terrain. It is optional.
3. `MyExportFolder\Terrains\VK_4258\Terrain_7\WeightMaps\` - weight maps for each layer of the terrain.
3. `MyExportFolder\Terrains\VK_4258\Terrain_7\Setup.txt` - an info file made by Real Editor. It contains the location and scale of the terrain and a layer setup needed for the material.
4. `MyExportFolder\Terrains.txt` - list of all exported terrains with their transforms.

### Reconstructing terrain geometry
Open the `Terrains.txt` file in your export folder. You should see a list of Terrain actors.

Repeat these steps for each terrain actor:
1. Select the **Landscape** mode in the UE4 by pressing the **Modes** button in the toolbar and clicking **Landscape**.
2. Select the **Manage** tab and press **New**.
3. In the appeared panel, click on **Import from file**.
4. Press a button with three dots and select the heightmap(e.g., `MyExportFolder\Terrains\Gmp Name\Actor Name\HeightMap.png`).
5. Set **Location** to 0, 0, 0.
6. Set **Scale** using values from the `Terrains.txt` file(e.g., 16, 16, 64).
7. Press **Import**.
8. Select landscape actor you've just created in the **World Outliner**.
9. Rename it to match the name in `Terrains.txt`.
10. Set **Location** using values from the `Terrains.txt` file(e.g., 15360, 15360, 0).

![Screenshot](https://64.media.tumblr.com/1268b70665024b5c2a45f48144127b4d/474d66ae4e17365d-b0/s1280x1920/caeb805de043371dfda2402c37d13f1d9e289f4e.jpg)

## Texturing the landscape
### Creating a master material
Open the setup txt file(`_TerrainName_Setup.txt`). There should be a line `Layers (N):`, where N stands for the number of layers. Let's say you have 5 layers. Go back to UE4 and create a simple layer blended material with 5 layers.

> I prefer to have multiple template materials with custom layers count, e.g., `TerrainTamplate_5L`, `TerrainTamplate_6L`, etc. All templates share the same layer naming scheme: `Layer_N`. This makes texturing much simpler.

Your material needs a scaler parameter that will multiply landscape coordinates. Create this parameter for each layer. The result of multiplication must be divided by 4 (scaling difference between Tera Online and UE4). Here is an example:

![Screenshot](https://64.media.tumblr.com/88334173c1fd4b3a3a8da79238cf751c/6fac65c3eb37f323-9f/s540x810/d1774740e6dc8f35c9f32ed358f18447f3b3e11c.jpg)

Here is an example of a simple 4-layered material:

![Screenshot](https://64.media.tumblr.com/db5905b0796d8350c99d8d7c7945c7ea/6fac65c3eb37f323-61/s1280x1920/de7791a882779f0bb8d8f885ceecaab4c30e8390.jpg)

> Tip: you might need a masked version of this material. Create a copy of the material with the **Masked** blend mode and add a **Landscape Visibility Mask** to the material's **Opacity Mask** input.

### Creating material instance
Create an instance of your material and open the setup text file. Copy **Mapping Scale** values from the file to your **Mapping Scale** parameters for each layer. Now go back to the file and find the material for each layer (e.g., `Material: VK_Terrain\MI\VK_Grass_AUT_07_MI`). Find this file in the Materials folder(e.g., `MyExportFolder\Materials\VK_Terrain\MI\VK_Grass_AUT_07_MI.txt`).

![Screenshot](https://64.media.tumblr.com/fd36449653843fa8ef0fdd717466675b/49f1af94feb89827-64/s2048x3072/a1e6e1b43892a4d83c8f735db03c4b84b0dc6f4f.jpg)

> Hint: if you are using Sublime Text, add the Materials folder to Sublime, press Ctrl + P, and enter the file's name to open it.

The file contains material parameters. Use it to assign correct textures and other parameters to your layer.
Repeat this for every layer of the material.

If you have a visibility map, duplicate your instance material and change its parent to the masked version of your master material.

### Importing layer weights
Select your landscape and switch to the **Landscape** mode. Open **Paint** tab. You should see a list of your layers. Starting from the first layer, press the **+** button and select **Weight-Blended Layer(normal)**. Save `LayerInfo` files to a folder of your choice. Repeat this for every layer.

Right-click the first layer and press "Fill layer". Wait till UE4 completes the operation. 

![Screenshot](https://64.media.tumblr.com/ce0bf8580c7a952de478278627db994e/40dcf96a0de6a1dd-08/s1280x1920/e37ceb54cc2edab216e7758fbe54c016443cc32b.jpg)

Right-click the second layer and press **Import from file**. In the navigation dialog, go to the `MyExportFolder\Terrains\WeightMaps\VK_4258\Terrain_7\` and select the second layer image `2_VK_Rock_ALL_13.png`. Repeat this for every other layer(except the first one) and use their weight map texture.

> To make the result more accurate, use Real Editor to open parent material for each layer material and modify your master material accordingly to the one in Real Editor.

![Screenshot](https://64.media.tumblr.com/8a473eb46c90576e4213eeef80a7e097/bcc50be2dea618cd-c0/s2048x3072/e9ae3061fd253cf8554c95be7dc0c58ff0687659.jpg)