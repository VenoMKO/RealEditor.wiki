# Installation

### 1. Download
You can get the latest version in the [Releases](https://github.com/VenoMKO/RealEditor/releases) section.
### 2. Unzip
Extract the Real Editor to any location.
### 3. Start
Open the extracted folder and start `Real Editor.exe`
### 4. Set Tera folder
In the **Settings** window, press **Browse...** and navigate to the `S1Game` folder of your client.
> Example path: `D:\Games\Gameforge\Tera\Client\S1Game`
If you want to use Real Editor with a 32-bit client(e.g., 92.04), use its `S1Game` folded instead, or turn on the **Use built-in 32-bit S1Game folder** checkbox.

![](https://i.gyazo.com/781545f0358e17aec432cdd3002aa756.png)
### 5. Associate GPK file format (optional)
This allows you to open GPK files from Windows File Explorer by double-clicking them.
Press the **Associate** button to enable this feature or skip this step. **Skip this step if you have an error.**
### 6. Save settings
Press **Apply** to save settings and continue.

### Welcome window
You can use this window to quickly open recent GPK files, or open GPK files by typing their names or from a hard drive.

![](https://i.gyazo.com/0f103b8dcd210235affd2ff6937f894c.png)

# Manual

The app works in a document-based manner, where each window represents a different GPK file(package).
You can open packages via **File** -> **Open...** or by clicking a file in the Explorer window. 
Please, note that some packages in the `CookedPC` folder have weird names, e.g., `6e7f2d00_98`. These packages are called Composite, and you can't edit them directly. To learn how to create mods scroll down to the [Wiki](https://github.com/VenoMKO/RealEditor/wiki/Installation-and-manual#wiki).

Any package has a table of contents that is shown on the left side of a window.

![](https://i.gyazo.com/1fcf94b3fdea4077e710c2b3ae7a8754.png)

On the right side of the window, there is a properties list. It contains various attributes related to the selected object. Some properties have tooltips and descriptions. RE handles properties automatically, but if you need to change something, keep in mind that some properties only represent a state(e.g., changing texture format property won't change the actual texture data). For example, you can change materials emissive color, translucency, or change texture maps.

**Object properties**

Some objects have references to other objects(e.g., materials(shaders) have references to textures). You can view and edit object properties by clicking on the properties text field and pressing the **...** button.

![s](https://i.gyazo.com/6c57838e7cdb2c7a6dfb34bc447cba78.png)

**RawData properties**

Some types of objects store object data as a **RawData** property. You can export and import this object data by clicking the properties text field and pressing the **...** button.

![s](https://i.gyazo.com/3ed199ebe5323b748ceb917321ad9c46.png)

**Most common object classes:**
| Icon | Class | Description |
| --- | --- | --- |
| ![s](https://i.gyazo.com/a5cc97c431e2e56b0f4c380aa4900ce8.png) | Package | Simple folder |
| ![s](https://i.gyazo.com/ac53a64ec96f62a99e034597b2c1a6e8.png) | Texture2D | Texture/Image object |
| ![s](https://i.gyazo.com/ac53a64ec96f62a99e034597b2c1a6e8.png) | TextureCube | Array of textures used for reflections |
| ![s](https://i.gyazo.com/ea311d1d8cca271c903995f3635fbbe5.png) | ObjectRedirector | Alias/Shortcut to an object |
| ![s](https://i.gyazo.com/32e1c82c0721ee60e4b88e62e2009838.png) | StaticMesh | Static 3D model (e.g., weapon) |
| ![s](https://i.gyazo.com/32e1c82c0721ee60e4b88e62e2009838.png) | SkeletalMesh | 3D model capable of vertex animations(e.g., costume) |
| ![s](https://i.gyazo.com/4bbdebf283fb280927fe0ba72a2fd3b9.png) | Material | Graph describing a shader program |
| ![s](https://i.gyazo.com/ccd953490c56ca854c6da7e5af6e70ea.png) | MaterialInstanceConstant | Copy of a Material with custom parameters |
| ![s](https://i.gyazo.com/d44d95a74d52567fc4c32d3efc50997b.png) | AnimSet | Set of skeletal mesh animations that share the same skeleton |
| ![s](https://i.gyazo.com/18c9703cf6efedc6786aff033b616542.png) | AnimSequence | Skeletal mesh animation. Child of an AnimSet |
| ![s](https://i.gyazo.com/1a182b01036d05b2ba30fabe954ea8a2.png) | SoundNodeWave | Sound/Music object |
| ![s](https://i.gyazo.com/ac6d63e1212c6c57c7e1002eb986cb8c.png) | Level | Map, level or dungeon |
| ![s](https://i.gyazo.com/e9f5c5fd297a01e946e0608db52d9fef.png) | StreamingLevel | Dynamicaly loaded map, level or dungeon |

***

# [Wiki](https://github.com/VenoMKO/RealEditor/wiki)


* [Costume GPK files[EN]](https://github.com/VenoMKO/RealEditor/wiki/Costumes-and-their-GPK-files-%5BEN%5D)
* [Accessory GPK files[EN]](https://github.com/VenoMKO/RealEditor/wiki/Accessories-and-their-GPK-files-%5BEN%5D)
* [How to open 32-bit GPK files](https://github.com/VenoMKO/RealEditor/wiki/How-to-open-32-bit-GPK-files)

### **Create mods**
* [Create a texture mod](https://github.com/VenoMKO/RealEditor/wiki/Create-a-composite-mod)
* [Create a 3D model mod](https://github.com/VenoMKO/RealEditor/wiki/Edit-3D-models)
* [Swap 3D models(e.g., costumes)](https://github.com/VenoMKO/RealEditor/wiki/Swap-3D-models)
* [Create a sound mod](https://github.com/VenoMKO/RealEditor/wiki/Export-and-Import-music-and-sounds)

### **Export assets**
* [Export a 3D model](https://github.com/VenoMKO/RealEditor/wiki/Export-a-3D-model)
* [Export animations](https://github.com/VenoMKO/RealEditor/wiki/Export-animations)
* [Export DataCenter.dat](https://github.com/VenoMKO/RealEditor/wiki/Export-DataCenter.dat-as-XML-or-JSON)
* [Export Levels, Maps, Dungeons to Unreal Engine 4](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4)
* [Export/Import sounds and music](https://github.com/VenoMKO/RealEditor/wiki/Export-and-Import-music-and-sounds)
* [Export SpeedTrees](https://github.com/VenoMKO/RealEditor/wiki/Export-trees-foliage(SpeedTree)-3D-models)

### **Help**
* [Troubleshooting](https://github.com/VenoMKO/RealEditor/wiki/Troubleshooting)
* [Smartscreen and Antiviruses](https://github.com/VenoMKO/RealEditor/wiki/Smartscreen-and-Antiviruses)
* [Install mods](https://github.com/VenoMKO/TMM#tmm-tera-mod-manager)
