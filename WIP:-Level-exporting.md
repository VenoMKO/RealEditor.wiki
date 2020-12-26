# Guide is not finished. The functionality is not released yet. Go away!

## Exporting a level

TBD

## Reconstructing terrain aka landscape
> Some maps have no terrain. In this case, you can skip this part. Also, some terrains don't have holes, thus have no visibility map.

### Information needed to import a terrain
In the `Terrains` folder, you should see a list of heightmaps, visibility maps(optional), and text info files:
1. `VK_4258_Terrain_7_HeightMap.png` - heightmap used to create the geometry of the terrain named `Terrain_7` in the package `VK_4258`.
2. `VK_4258_Terrain_7_VisibilityMap.png` - visibility map for this terrain. This map contains landscape transparency.
3. `VK_4258_Terrain_7_Setup.txt` - an info file made by Real Editor. It contains the location and scale of the terrain and a layer setup necessary for texturing.

### Importing heightmaps

Select the **Landscape** mode in the UE4 by pressing the **Modes** button in the toolbar and clicking **Landscape**. Select the **Manage** tab and press **New**. In the appeared panel, click on **Import from file**. Press a button with three dots and select a height map of the terrain you want to import. Now open the setup txt file(`_TerrainName_Setup.txt`) and copy-paste scale values from the file to the panel in UE4(e.g., X:16, Y:16, Z:64) and press **Import**.

Switch back to the **Selection** mode and select the new landscape actor. Rename it for convenience. Now copy-paste location values from the setup file to the landscape actor.

### Importing visibility map
> This step is optional if you don't have the visibility map.

Create a simple hole material with the "Landscape Visibility Mask" expression connected to the **Opacity Mask** input. Assign this material to the landscape's **Hole Material** socket.
Select your landscape and switch to the **Landscape** mode. Select the **Sculpt** tab and press **Visibility**. In the landscape panel, right-click the **Visibility** layer and press **Import from file**. Select the visibility map(`_TerrainName_VisibilityMap.png`). Now your geometry is ready.

[Screenshot here]

## Texturing the landscape
### Creating a master material
Open the setup txt file(`_TerrainName_Setup.txt`). Scroll down to the end of the file and check the last layer. It should say `Layer_N` where N stands for the number of layers. Let's say we have 5 layers. Go back to UE4 and create a simple layer blended material with 5 layers.

> I prefer to have multiple template materials with custom layers count, e.g., `TerrainTamplate_6L`, `TerrainTamplate_7L`, etc. All templates share the same layer naming scheme: `Layer_N`. This makes texturing much simpler.

Here is an example of a 6-layered material:

[Screenshot here]

Your material needs a scaler parameter that will multiply landscape coordinates with and a custom mapping scale for each later. Create these parameters for each layer. The result of multiplication must be divided by 4 (scaling difference between Tera Online and UE4). Here is an example:

[Screenshot here]

### Creating material instance
Now create an instance of your master material.

> Don't forget to create a copy of the material with a visibility mask if you have one.

### Filling layers
Create an instance of your material and open the setup text file. Copy **Mapping Scale** values from the file to your **Mapping Scale** parameters for each layer. Now go back to the file and find the material for each layer (e.g., `Material: VK_Terrain\MI\VK_Grass_AUT_07_MI`). Find this file in the Materials folder(e.g., `MyExportFolder\VK_Terrain\MI\VK_Grass_AUT_07_MI.txt`).

> Hint: if you are using Sublime Text, add the Materials folder to Sublime, press Ctrl + P, and enter the file's name to open it.

The file contains material parameters. Use it to assign correct textures and other parameters to your layer.
Repeat this for every layer of the material.

If you have a visibility map, duplicate your instance material and change its parent to the masked version of your master material.

### Importing layer weights
Select your landscape and switch to the **Landscape** mode. Open **Paint** tab. You should see a list of your layers. Starting from the first layer, press the **+** button and select **Weight-Blended Layer(normal)**. Save `LayerInfo` files to a folder of your choice. Repeat this for every layer.

[Screenshot here]

Right-click the first layer and press "Fill layer". Wait till UE4 completes the operation. Right-click the second layer and press **Import from file**. In the navigation dialog, go to the `MyExportFolder\Terrains\WeightMaps\VK_4258\Terrain_7\` and select the second layer image `2_VK_Rock_ALL_13.png`. Repeat this for every other layer(except the first one) and use their weight map texture.

[Screenshot here]

> To make the result more accurate, use Real Editor to open parent material for each layer material and modify your master material accordingly to the one in Real Editor.