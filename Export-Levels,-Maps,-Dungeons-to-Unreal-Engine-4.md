> This guide will show you how to export a map from Tera and Import this map to Unreal Engine 4

![Screenshot](https://64.media.tumblr.com/f30cc9ca3fafd5685d0ca3ddf66e18e4/a84db4cf51be8fc1-ab/s2048x3072/d4d5ac3bd672e13f28988acdf7d88a72c8300df4.jpg)

# Table Of Contents
1. [Requirements](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#requirements)
2. [Limitations](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#limitations)
3. [GMP lookup](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#GMP-lookup)
4. [Export configuration](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#export-configuration)
5. [Install RE Helper plugin](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#add-re-helper-to-your-ue4-project)
6. [Import textures](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#import-textures)
7. [Import sounds](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#import-sounds)
8. [Import skeletal meshes](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#import-skeletal-meshes)
9. [Import SpeedTrees](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#import-speedtrees)
10. [Import static meshes](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#import-static-meshes)
11. [Import material placeholders](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#materials)
12. [Import landscape](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#landscape-aka-terrain)
13. [Create complex collisions](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#complex-collisions)
14. [Import actors](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#importing-actors)
15. [Re-create materials](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#materials-1)
16. [Fix SpeedTrees](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#speed-trees)
17. [Interp animations](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#interp-actor-animations)
18. [Aero Volumes](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#aero-volumes)
19. [Summary](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#result-and-what-to-do-next)
20. [Troubleshooting](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#troubleshooting)

# Requirements
The guide expects you to have some basic UE4 experience and an intermediate-advansed knowledge of UE Materials.
1. Unreal Engine 4.27 - [www.unrealengine.com](https://www.unrealengine.com/)
2. Real Editor v.1.70 or higher - [GitHub](https://github.com/VenoMKO/RealEditor/releases)
3. RE Helper plugin for Unreal Engine - [GitHub](https://github.com/VenoMKO/RE-Helper-Plugin)
4. Spt2Fbx for SpeedTree conversion - [GitHub](https://github.com/VenoMKO/Spt2Fbx)
> RE Helper was made for UE 4.27. If you want to use a different version of UE, you'll need to recompile the plugin.

# Limitations
RE won't export:
* Animations
* Brushes
* Cameras
* Particle Systems
* SkySystems
* Procedural Foliage
* Level Sequences (including actors, dynamically spawned by a sequencer/manteene)
* Level Streaming setups
* Dynamically spawned actors(Castles, Mobs, NPCs, etc.)

# GMP lookup
The maps are stored in GMP packages in `S1Game\CookedPC\Art_Data\Maps\`. Some GMP names are not very obvious, so I made a list with the in-game names here: [Map names](https://github.com/VenoMKO/RealEditor/wiki/Map-names). Some old GMP names from the list do not exist in the 64-bit client but may be added in the future by BHS.

> **Tip:** You can open a GPK or GMP by its name. In any package window press **File** -> **Open by name...** and type the package name.

When you open a GMP, RE finds and selects the persistent level automatically. You can press **Preview** to check if the GMP is the one you are looking for. RE won't show you terrain, and there will be some missing textures or wrong colors, but this should be enough to recognize the level.

# Export configuration

Press **Export**. You'll see a window with various settings. Select an empty destination folder and set up the desired options.
> Destination folder **must** be empty. Alternatively, check the **Override files** option.

![Screenshot](https://64.media.tumblr.com/be2b3423cb9053a68216b9c6544b737d/37f893c01cd537e2-f6/s2048x3072/dac6204a12ec193950fd2adc53550333a682fb81.png)

### Actors:

The actors table contains a list of actor classes that RE can export. If you don't want to export some actors, uncheck their classes.

| Class | Description |
| --- | --- |
| Aero Volumes | Areas on the map with specific lighting and post-process settings. RE converts these to Trigger volumes. |
| Blocking Volumes | Areas with restricted movement (e.g., invisible walls). |
| Lights | Various lights(e.g., point, spot, directional). |
| Emitters | RE can't export particle systems, but this option allows you to export emitter nodes with correct world transforms. |
| Interp Actors | Static Meshes with Interpolated animations(you will need to recreate these animations). |
| Prefabs | Premade actors. UE4 does not have this class. Thus, RE will build each prefab as an individual actor with multiple components. |
| Skeletal Meshes | 3D objects capable of vertex animations(RE can't export animations yet). |
| Sounds | Ambient sound actors, S1MusicVolumes, and ReverbVolumes. |
| SpeedTrees | Trees and/or billboard leaves. |
| Static Meshes | Static 3D objects(e.g., buildings, props, etc.). |
| Terrains | Actors that represent soil/landscape. |
| Water Volumes | Waterbodies. RE converts these to Trigger volumes. |

### Options:

* General
* * Global scale - RE will scale exported level by this value.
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
* * Split weightmaps - save weightmaps to individual files. If unchecked RE will export splat maps instead.
* Models
* * Export LODs - save static mesh LODs(you will need to configure LOD distances in UE4).
* * Export MLODs - save MLOD actors.
* * Export collisions - save convex collisions.
* * Export lightmap UVs - self-explanatory.

> **Tip:** To preserve original coordinates set **Global scale** to "1.0".

> **Tip:** this guide shows how to export all streaming levels to a single persistent level. If you want to create a proper level streaming, you would want to enable the **Split T3D** option to group actors.

Press **Export** and wait for RE to complete. Any error will be saved to the `Errors.txt` file in the destination folder.

# Add RE Helper to your UE4 project

If you don't have a UE4 project, create one(C++ or Blueprints does not matter). 
Open your UE4 project folder and copy the `REHelper` folder to the `Plugins` folder. If you don't have the `Plugins` folder, create one.

![Screenshot](https://64.media.tumblr.com/328b54261683483ac8dd756d4aee218e/a7bce9bec25bf176-1b/s1280x1920/d8486a5d2cc3ec12b06d65c9c9392496fd9d9a71.jpg)

Now open your project in Unreal Editor, and you should see the RE icon in the toolbar.
If you have a different version of UE4, you might need to recompile the plugin.

![Screenshot](https://64.media.tumblr.com/2c060e98b4bdd81772f09e013606e2cd/6fac65c3eb37f323-01/s500x750/9c284f66afbdcac657572e165afbde0d67d7b7d2.jpg)

# Import textures

1. Open the `Content` folder in UE Content Browser. 
2. Open the `Textures` folder in your export folder in File Explorer(e.g., `MyExportFolder\Textures`).
3. Drag the `S1Game` folder from `Textures` to UE Content Browser and wait till Unreal Editor completes the import operation.
4. Click on the RE Plugin icon and select **Fix textures...** menu.
5. In the dialog, select the `Textures.txt` file in your export folder.

![Screenshot](https://i.gyazo.com/153af3520794f65b2167063a72ae3182.png)
![Screenshot](https://i.gyazo.com/160b689d62e55f1af6159811ea2dd19a.png)

# Import sounds
> Skip this step if you don't have the `Waves` folder.

**Important!** To properly import sound cues you need to use [RE Helper v.2.0](https://github.com/VenoMKO/RE-Helper-Plugin) or higher.

1. Open the `Content` folder in UE Content Browser
2. Open the `Waves` folder in your export folder in File Explorer(e.g., `MyExportFolder\Waves`).
3. Drag the `S1Game` folder from `Waves` to UE Content Browser and wait till Unreal Editor completes the import operation.
4. Click on the RE Plugin icon and select **Import Cue list...** menu.
5. In the dialog, select the `Cues.txt` file in your export folder.

# Import skeletal meshes
> Skip this step if you don't have the `SkeletalMeshes` folder.

1. Open the `Content` folder in UE Content Browser. 
2. Open the `SkeletalMeshes` folder in your export folder in Explorer(e.g., `MyExportFolder\SkeletalMeshes`).
3. Drag the `S1Game` folder from `SkeletalMeshes` to UE Content Browser.
4. In the Fbx Import Options window change these settings:
* * Mesh > Normal Import Method - **Import Normals and Tangents**
* * Material > Search Location - **Do Not Search**
* * Material > Material Import Method - **Do Not Create Material**
5. Press **Import All**.

# Import SpeedTrees
> Skip this step if you don't have the `SpeedTrees` folder.

Tera uses the dated SpeedTree format **SPT** v.4.X. UE4 does not support it, and it's impossible to convert it to a modern SpeedTree format. The only way is to build static meshes from SPTs. To do this, you will need my Spt2Fbx tool(Link in the [Requirements](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#requirements)). Alternatively, you can use SpeedTree CAD 4 with a paid license.

### Convert SPT to FBX
1. Open the `SpeedTrees` folder in your export folder in Explorer(e.g., `MyExportFolder\SpeedTrees`).
2. In another Explorer window, open the Spt2Fbx folder.
3. Drag the `S1Game` folder from `SpeedTrees` on to `Spt2Fbx.exe`.

### Import converted models to UE4
1. Open the `Content` folder in UE Content Browser. 
2. Drag the `S1Game` folder from `SpeedTrees` to UE Content Browser.
3. In the Fbx Import Options window, change these settings:
* * Mesh > Generate Missing Collision - Disable.
* * Mesh > Normal Import Method - **Import Normals and Tangents**
* * Material > Search Location - **Do Not Search**
* * Material > Material Import Method - **Do Not Create Material**
5. Press **Import All**. Ignore error messages about unsupported SPT format.

# Import static meshes
> Skip this step if you don't have the `StaticMeshes` folder.

1. Open the `Content` folder in UE Content Browser. 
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
1. Click on the RE Plugin icon and select the **Import materials...** menu.
2. In the dialog, select the `MaterialsList.txt` file in your export folder.
The plugin will create all material dummies with their parameters and material instances with the correct texture, vector, and scalar parameter overrides.

### Assign correct default materials to previously imported models
1. Click on the RE Plugin icon and select the **Set defaults...** menu.
2. In the dialog, select the `DefaultMaterials.txt` file in your export folder.
RE Plugin will assign correct materials to the imported assets.

# Landscape aka Terrain
> Skip this step if you don't have a `Terrains` folder in your export folder.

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

## Texture landscape
### Create master materials
You will need to create layer blended materials for your terrain actors. Go through all Setup.txt files of your terrains and check what materials you need(e.g., 5, 6, 7, and 8 layers materials)

> I prefer to have multiple template materials with custom layers count, e.g., `Terrain5L`, `Terrain6L`, etc. All templates share the same layer naming scheme: `Layer_N`. This makes texturing much more straightforward, and I don't need to create new materials for each map/level.

Your material needs a scalar parameter that will multiply landscape coordinates. Create this parameter for each layer. The result of multiplication must be divided by 4 (scaling difference between Tera Online and UE4). Here is an example:

![Screenshot](https://64.media.tumblr.com/88334173c1fd4b3a3a8da79238cf751c/6fac65c3eb37f323-9f/s540x810/d1774740e6dc8f35c9f32ed358f18447f3b3e11c.jpg)

Here is an example of a simple 4-layered material:

![Screenshot](https://64.media.tumblr.com/db5905b0796d8350c99d8d7c7945c7ea/6fac65c3eb37f323-61/s1280x1920/de7791a882779f0bb8d8f885ceecaab4c30e8390.jpg)

> **Tip:** you might need a masked version of this material. Create a copy of the material with the **Masked** blend mode and add a **Landscape Visibility Mask** to the material's **Opacity Mask** input.
>
> ![Screenshot](https://64.media.tumblr.com/ed3fdbe091ce4de071749615dde88ed9/fde9f286e2b65111-79/s540x810/5b5a83912dae6d156900a7de14d68a46d1c7c1b9.jpg)

### Creating material instance
Once you have made all the terrain master materials, you can start creating instances for each of your terrain actors.

Create a new **Material Instance** by right-clicking in the **Content Browser** and selecting **Materials and Textures** -> **Material Instance**. Name it after your Terrain. 

![Screenshot](https://64.media.tumblr.com/6c34ce43279cd0aeadde0d256425d907/b8db74557c4102c1-d6/s1280x1920/bef5e4c6d98b7435b08d520b9054136f73b808c4.jpg)

Select a master material with the correct number of layers, as a Material Instances **Parent** material. 

![Screenshot](https://64.media.tumblr.com/febcc7259c042b2f7bc92656d5bccbe9/b8db74557c4102c1-3d/s2048x3072/69972e6e9fea056eb00d2ac0ecdc40e038f9c4eb.jpg)

Now copy all parameters to the corresponding layers:

![Screenshot](https://64.media.tumblr.com/6bb4cbb1b874f4a26ce607f36c645d85/b8db74557c4102c1-0d/s2048x3072/bb5bd5b5cfa34d395a31262d4dfaac48c46da928.jpg)

Repeat this for every landscape. When you are done, assign the material instances to corresponding landscape actors.
Now all your landscapes should be pitch-black. 

![Screenshot](https://64.media.tumblr.com/bbee78a085c37fdc4b2201bb6476b4fa/0a756fa8316a55cb-17/s1280x1920/71d62e618a023d543b32f117aed97438a364676a.jpg)

### Import layer weights
> Make sure to set **Layer Alphamap Type** to **Layered**
1. Select your landscape and switch to the **Landscape** mode.
2. Open **Paint** tab.

You should see a list of your layers. Starting from the first layer, press the **+** button and select **Weight-Blended Layer(normal)**. Save `LayerInfo` files to a folder of your choice. Repeat this for every layer.

![Screenshot](https://64.media.tumblr.com/a18b3ddab69499c9c39dd107e5c450ba/0a756fa8316a55cb-2a/s1280x1920/93ff07842419e2ef69f0ca856a038c8b2cb03ff2.jpg)

Now your landscape should be filled with a base layer texture.

Right-click the second layer and press **Import from file**. In the navigation dialog, go to the `MyExportFolder\Terrains\VK_4258\Terrain_7\WeightMaps` and select the second layer image `2_VK_Rock_ALL_13.png`. Repeat this for every other layer except the first one.

![Screenshot](https://64.media.tumblr.com/430989287d1a9f4bbeff6cf766af4bc2/64a003b9fecf6540-d1/s1280x1920/ca12b7b1ee3898eb60f77ef475389ae05b562c85.jpg)

> **Tip:** If your landscape has gray checkboard squares, your material ran out of texture sampler slots. Open the material and change **Sampler Source** of every texture sampler to **Shared: Wrap**. This will free some sampler slots.

### Import visibility maps
Some terrains should have hidden parts or holes. RE generates a `VisibilityMap.png` for every terrain with transparency.
If any of your terrains have such maps, you'll need to:
1. Duplicate terrains Material Instance and change its parent to a masked one with a **Landscape Visibility Mask** expression.
2. Assign this Material Instance to the landscape's hole material socket.
3. Switch to landscape mode and select the **Sculpt** tab.
4. Press **Visibility** in the toolbar.
5. In the tool's panel, right-click the **Visibility** layer and import the `VisibilityMap.png`.

![Screenshot](https://64.media.tumblr.com/38f9c233c4c7731ce4dd6a0a4b26e07a/fde9f286e2b65111-ee/s1280x1920/03866a2b410bcb98eacc26fc71db134785ff4ff8.jpg)

> **Tip:** If after importing a visibility map, the terrain has black squares along the border, switch to paint mode, fill the first layer, and reimport weight maps.
>
>![Screenshot](https://64.media.tumblr.com/62902e5eaf2e394c71779865bc7cf923/ac5804a534662ae3-ee/s1280x1920/38f0b6cc3e03b8e41e557286eb4df90a79a20be4.jpg)

### Landscape result
Now you should see something like this:
![Screenshot](https://64.media.tumblr.com/8a473eb46c90576e4213eeef80a7e097/bcc50be2dea618cd-c0/s2048x3072/e9ae3061fd253cf8554c95be7dc0c58ff0687659.jpg)

# Complex collisions
> Skip this step if you don't have the `ComplexCollisions.txt` file in your export folder.

Open the `MyExportFolder\ComplexCollisions.txt` in any text editor. This file contains a list of meshes that need complex collisions.
Find each mesh from the file in UE4 **Content Browser**, and change these properties:
* Collision > Collision Complexity - Use Complex Collisions As Simple
* Collision > Customized Collision - Enable

![Screenshot](https://64.media.tumblr.com/4084888a2f11f58d33f5cfd4d007e620/2befec55f652f70f-3c/s640x960/c207390b4488efa4df4a49b401a8ba65d155982e.jpg)

# Importing actors
1. Click on the RE Plugin icon and select the **Import actors...** menu.
2. In the dialog, select a *.T3D file.

> **Tip:** Unreal Editor may freeze for a few seconds or even minutes, depending on the level. Importing light actors may take up to 15 minutes. Give UE some time.

Repeat this for every T3D file in your export folder. **Make sure you don't import the same file twice!**

### Fix SpeedTrees
> Skip this step if you don't have SpeedTrees
1. Click on the RE Plugin icon and select the **Fix SpeedTrees...** menu.
2. In the dialog, select the `SpeedTreeOverrides.txt` file.

RE Helper will assign correct material overrides to SpeedTree actors.

### Result
At this point, you should have all the geometry of the level in the scene. The textures will look glossy, and some objects won't have any textures at all. It's Ok.
![Screenshot](https://64.media.tumblr.com/0feeeaeb7e5b5fc8e01088f5e4e0a83a/93865ce52bc9a73a-c9/s2048x3072/f70f4d7e67889f556c20be0cfbe6940c7073ff58.jpg)

# Materials
To fix the issues with textures, you need to make proper materials. This is the hardest part since UDK and UE4 have different lighting calculations.

In the **Content Browser**, go to the `S1Game` folder and turn on a filter to show only materials.

You should see a list of master materials or material templates. On the good side, most of these materials are shared across maps, so you need to create them only once.

> Skip all the materials with a **_leafs** suffix. These are billboard materials for Speed Trees.

### Converting UDK materials to UE4
> If you are going to create your own materials, skip this step.

As an example, I will show how to convert `MatTemplet0000`.
Hover your mouse cursor on the `MatTemplet0000` in **Content Browser**. You will see a tooltip with the material details.

![Screenshot](https://64.media.tumblr.com/ad0015fcf954e5c9e57fcbe747eb9260/8c3fe55e62bccb6b-79/s640x960/a54e7d82214ca9cb629bbec126f048436734b091.jpg)

There is a **Path** attribute: `/Game/S1Game/S1_MI/Mat`. Use it to find Tera material.

RE creates all objects in such a way that you can find original objects in Tera. If you ignore the `/Game/S1Game` part of the path, you get Tera path `/S1_MI/Mat` plus object name `MatTemplet0000`.

`S1_MI` is a GPK name this object lives in, and `Mat` is an internal GPK path. Switch to RE window and press **File** -> **Open by name...** and enter `S1_MI`. Then navigate to the `Mat` folder. You should see the `MatTemplet0000` object. Select it.

![Screenshot](https://64.media.tumblr.com/79269678c6c6d0137e5cc14a854ca6b2/8c3fe55e62bccb6b-08/s2048x3072/fb442fea4835ef7e531bd935910be735d7d55471.jpg)

There is a material graph in the center of the window. This graph describes material in UDK. 
In UDK, materials go from right to left, and in UE4 from left to right. Also, as I said earlier, UDK and UE4 have different light calculations and shading models. Thus there is no 1 to 1 conversion. For example, UE4 has no **Specular Color** and **Speculat Power**, but it has a **Specular** input that takes a scalar value from 0 to 1 to describe non-metallic surfaces' specularity. Some materials use custom shading model **MLM_S1Phong** that has additional inputs like **Backface Color**.

Now open the `MatTemplet0000` in UE4:

![Screenshot](https://64.media.tumblr.com/0afc8c759a65e9b8ab497c2d398f2d22/8c3fe55e62bccb6b-e2/s2048x3072/35d57b725c03c5a0f0cd152edbcd0e05586b1b33.jpg)

You will see a material generated by RE. It contains all material parameters and a chain of `Adds` to connect everything. Delete all the nodes with **Delete me** description.

Now recreate the graph from RE in UE4:

![Screenshot](https://64.media.tumblr.com/34d93b0f33879dfa4ba4154fc8eb420b/8c3fe55e62bccb6b-bf/s1280x1920/45bb3c8715be37373d6aa9066de42a01a07f55fe.jpg)

Keep in mind that UE4 does not support a normal map compression with an alpha channel. As a workaround, RE saves normal maps' alpha channel as a separate texture with the `_Alpha` suffix and creates a separate texture parameter with the same suffix.

You don't need to recreate the exact copy of the material. Create one that looks good for you.

> **Tip:** Some materials have non-opaque blending(Masked, Translucent, etc.). RE shows this info in the **Properties** panel:
>
> ![Screenshot](https://64.media.tumblr.com/29458f565d6ae383b161097cdd84a7fa/1121a24083e01458-01/s400x600/f0d6627d9112d31ec0901d505c592a85f3d9da6a.jpg)
>
> **Tip:** Tera has copies of the same material in different packages. You can check if they are equal and copy-paste material expressions between these materials to save time.

# Speed Trees
> Skip this step if you don't have Speed Trees.

Now you need to create all billboard materials ending with the **_leafs** suffix.

Let's say your material is called `MatTemplet0003A_leafs`. Open the `MatTemplet0003A` material and copy all expressions. Now open the `MatTemplet0003A_leafs` and paste the expressions there. Now you need to make this material act like a billboard or sprite. To do that create this additional graph:

![Screenshot](https://raw.githubusercontent.com/VenoMKO/Spt2Fbx/master/gitresources/billboard_material.png)

Now connect the **Diffuse** node to the Lerp in the Dimming section and replace the normal map with yours:

![Screenshot](https://64.media.tumblr.com/541df98d0ee425aafc0fde52d132a6bf/7c547e32934a47d9-68/s2048x3072/fce52e6797488d853f0fb1debd437ee0d58a6d6b.jpg)

Now your Speed Tree should look like one in Tera:

![Screenshot](https://64.media.tumblr.com/65bb2e41a6b679147bbb29899865ecf3/35348223b4e1fbd8-79/s1280x1920/86aabadf5d7ee3f811b92133333bad20e6c408b6.jpg)

# Interp actor animations
> Skip this step if you don't have Interp actors.

Type "InterpActor" in the **World Outliner** to find all your Interp Actors:

![Screenshot](https://64.media.tumblr.com/ea20a479c0eddf1f2f08dd6a7a90fae2/b72844adfe6aae32-e3/s2048x3072/ef1c295f1aca94454c85eb5b310d247a930bf296.jpg)

You will need to create interp animations for each of these actors. To find actors in RE split the actor name into two pieces:
`VK_4258_InterpActor_1` -> `VK_4258` and `InterpActor_1`. The first part is the GMP name, the second part is the object name. You can find all actors under the `PersistentLevel` object.

![Screenshot](https://64.media.tumblr.com/65c2683d8006d7d6b6d3ccd823929076/80e237bbc62a067e-f3/s2048x3072/a9b0b988f0cc3638eacc40eed751e84b1856ddb6.jpg)

You can see the **Physics** parameter in the **Properties** panel on the right. This parameter describes the animation type. In this case, it is **Rotating**. And below there is a property called **Rotation Rate**. This property is shown in internal UDK angle values. To convert these values to Euler angles use this formula: Value x (180 / 32768). For example 218 x (180 / 32768) = 1.197. This value is the rotation rate you want to use in UE4. Now you can create a blueprint that will rotate your actor at this rate.

# Aero Volumes
Unfortunately, Unreal Engine 4 does not have any alternative for these actors. Real Editor converts these volumes to basic Trigger volumes. To properly handle aero changes you will need to implement a custom blueprint/class that would interpolate light and post-process settings based on character position. Here is a small diagram showing how Aero Volumes interact:
![aero](https://i.gyazo.com/84ec620dd7fd991f53a0afdda5649f69.png)

To find correct aero settings use Real Editor. Open the GMP with your Aero Volume and find the corresponding Actor(e.g., `AeroVolume_0`). Select the **AppliedAeroSet** property In the properties panel, click the text field, and press the **...** button. In the opened dialog click **Show**.

![aero2](https://i.gyazo.com/e3d2c1732b43863aeba9ffe62fe7e1ca.png)

# Result and what to do next

From here you would want to fix lights since they work differently in UE4. Also, you could export the level's SkySystem from RE. Anyway, this is all for this guide. You can literally do anything with this level as long as you don't break the copyright law :)

![Screenshot](https://64.media.tumblr.com/4afbc946b279d48553714d7bce640c52/94c7c7182c705192-9f/s2048x3072/645378b21bc8c69759521c6475de68ab7efaf4e1.jpg)

# Troubleshooting

* Errors in the Errors.txt like `Error! Failed to load streamed level: SomeName.gmp!`
* * Check if the particular file exists. If it does, export it separately to a different folder. If the GMP does not exist, ignore the error.

* Some actors are misplaced or clipping.
* * Check these objects in Tera. If they are OK in-game, send me the GMP name.

* Some actors with multiple materials have odd textures.
* * Find the actor in RE and check it's **Materials** property. Change your materials accordingly.
* * Make sure the object's Normal map uses **Normalmap(DXT5, BC5 on DX11)** compression. Also, check that Material samples Normal Map as **Normal** texture.

* Missing collisions
* * Make sure actors don't have **No Collisions** profile in UE4. If they do, Tera level artists disabled collisions for that object. If not, make sure you've created all Complex Collisions from the `ComplexCollisions.txt`.
* * RE can't export Blocking Volumes and kDOP collisions.

* Exported level is too big/small
* * Use the **Global Scale** option in the export options to adjust the level scale.

* Exported level coordinates are different from the `DataCenter.bin` or server's `Datasheet` folder
* * Set **Global Scale** to "1.0" in the **Level Export Options** window.

* Landscape has some parts that are hidden in the game
* * You forgot to import a VisiblityMap for this terrain. [Import visibility maps](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#import-visibility-maps)

* Landscape has a few gray squares
* * Your material ran out of Texture Sampler sockets. Change **Sampler Source** to **Shared: Wrap** for every Texture Sample in your material.

* Objects have no transparency
* * Set the correct **Blend Mode**(i.e. Masked) for your material. You can find it the same way as described here: [Converting UDK materials to UE4](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4#converting-udk-materials-to-ue4).