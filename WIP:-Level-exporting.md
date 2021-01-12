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

Tera uses the dated SpeedTree format **SPT** v.4.X. UE4 does not support it and it's impossible to convert it to a modern SpeedTree format. Instead, you need to build static meshes from SPTs. To do this you will need my Spt2Fbx tool(See [Requirements](https://github.com/VenoMKO/RealEditor/wiki/WIP:-Level-exporting#requirements)).

### Convert SPT to FBX
1. Open the `SpeedTrees` folder in your export folder in Explorer(e.g., `MyExportFolder\SpeedTrees`).
2. In another Explorer window open the Spt2Fbx folder.
3. Drag the `S1Game` folder `SpeedTrees` onto `Spt2Fbx.exe`

### Import converted models to UE4
1. Open the `Contents` folder in UE Content Browser. 
2. Drag the `S1Game` folder from `SpeedTrees` to UE Content Browser.
3. In the Fbx Import Options window change these settings:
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

# Information needed to import a terrain
Terrain information is exported to a separate folder for each GMP file(e.g., `VK_4258`). Since one GMP can host multiple terrains, Real Editor saves each terrain into its own folder(e.g., `Terrain_7`):
1. `MyExportFolder\Terrains\VK_4258\Terrain_7\HeightMap.png` - heightmap used to create the geometry of the terrain named `Terrain_7` from the `VK_4258.gmp`.
2. `MyExportFolder\Terrains\VK_4258\Terrain_7\VisibilityMap.png` - visibility map for this terrain. This map contains landscape transparency.
3. `MyExportFolder\Terrains\VK_4258\Terrain_7\Setup.txt` - an info file made by Real Editor. It contains the location and scale of the terrain and a layer setup necessary for texturing.

## Reconstructing terrain geometry
### Importing heightmaps

Select the **Landscape** mode in the UE4 by pressing the **Modes** button in the toolbar and clicking **Landscape**. Select the **Manage** tab and press **New**. In the appeared panel, click on **Import from file**. Press a button with three dots and select a height map of the terrain you want to import.

![Screenshot](https://64.media.tumblr.com/1268b70665024b5c2a45f48144127b4d/474d66ae4e17365d-b0/s1280x1920/caeb805de043371dfda2402c37d13f1d9e289f4e.jpg)

Now open the setup txt file(`_TerrainName_Setup.txt`) and copy-paste scale values from the file to the panel in UE4(e.g., X:16, Y:16, Z:64) and press **Import**.
Switch back to the **Selection** mode and select the new landscape actor. Rename it for convenience. Now copy-paste location values from the setup file to the landscape actor.

![Screenshot](https://64.media.tumblr.com/b5e9c203ef9488699fb6572e19bf048c/649567e9fb80a2f0-44/s1280x1920/d20a56e68020f3c7662bbc13befac447799bd475.jpg)

> Repeat these steps for all terrains you have and continue to the next step.

### Importing visibility map
> This step is optional. If you don't have a visibility map, skip to the [texturing part](https://github.com/VenoMKO/RealEditor/wiki/WIP:-Level-exporting#texturing-the-landscape)

Create a simple hole material with the "Landscape Visibility Mask" expression connected to the **Opacity Mask** input. Assign this material to the landscape's **Hole Material** socket.

![Screenshot](https://64.media.tumblr.com/fdbb1f843f285da67a788655da35e476/474d66ae4e17365d-38/s640x960/f0702f8f513a98dcb0a115bf90ecccaf92811523.jpg)

Select your landscape and switch to the **Landscape** mode. Select the **Sculpt** tab and press **Visibility**. In the landscape panel, right-click the **Visibility** layer and press **Import from file**. Select the visibility map(`_TerrainName_VisibilityMap.png`). Now your geometry is ready.

![Screenshot](https://64.media.tumblr.com/055c958fefb38ecc7dfebf5e32de05a4/474d66ae4e17365d-10/s1280x1920/13c91058f81ffcaabe5a8f3687e3a465b46fb2cb.jpg)

> Repeat these steps for all terrains you have and continue to the next step.

## Texturing the landscape
### Creating a master material
Open the setup txt file(`_TerrainName_Setup.txt`). Scroll down to the end of the file and check the last layer. It should say `Layer_N` where N stands for the number of layers. Let's say we have 5 layers. Go back to UE4 and create a simple layer blended material with 5 layers.

> I prefer to have multiple template materials with custom layers count, e.g., `TerrainTamplate_6L`, `TerrainTamplate_7L`, etc. All templates share the same layer naming scheme: `Layer_N`. This makes texturing much simpler.

Here is an example of a 4-layered material:

![Screenshot](https://64.media.tumblr.com/a2ef6d73ffd39cf64076cb1b48302b7d/4797c353ea0f7f5d-89/s2048x3072/4a8899efe2123415d2199d4b639f3f62a2290009.jpg)

Your material needs a scaler parameter that will multiply landscape coordinates with and a custom mapping scale for each later. Create these parameters for each layer. The result of multiplication must be divided by 4 (scaling difference between Tera Online and UE4). Here is an example:

![Screenshot](https://64.media.tumblr.com/8b65c3f4213fcec451ba6b349f6c4cbc/4797c353ea0f7f5d-69/s1280x1920/66b16e7d0869bf0480bcfb2374a62fb0e126f4d3.jpg)

> Don't forget to create a copy of the master material with a visibility mask if you have one.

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