## Installation

* Download the latest version in the Release section [here](https://github.com/VenoMKO/RealEditor/releases).
* Extract the application to any location.
* Start the Real Editor.exe
* In the **Settings** window, press **Browse...** and navigate to the `S1Game` folder of your client
  * Example path: `D:\Games\Gameforge\Tera\Client\S1Game`
  * You might need administrator rights to access the Tera folder
* Press **Associate** button
  * This will associate *.gpk files with Real Editor, and you will be able to open them from Explorer by double click
  * You may need administrator rights
* Hit **Apply**

![](https://64.media.tumblr.com/4496c7cdf0ef078e8640a4fe597c84d8/6785fabfc901002d-7e/s1280x1920/642d6961869405db1a9c19f6d3b7c55cc7bf38ea.png)

RE will cache your `S1Game` folder, load class packages, and decrypt mappers. This process is necessary for it to work correctly.

After the Progress Window, you will be presented with an Open dialog to select a package you want to open.

## Manual

The app works in a document-based manner, where each window represents a different package.
You can open packages via **File** -> **Open...** or by clicking a file in the Explorer window. 
Please, note that some packages in the `CookedPC` folder have weird names, e.g., `6e7f2d00_98`. These packages are called Composite, and you can't edit them directly.

Any package has a table of contents that is shown on the left side of a window.

On the right side of the window, there is a properties list. It contains various attributes related to the selected object. Some properties have tooltips and descriptions below. RE handles properties automatically, but if you need to change something, keep in mind that some properties only represent a state(e.g., changing texture format property won't change the actual texture data).

![](https://64.media.tumblr.com/37032ec956342597a57762e16e6e5989/261176c41b55d77b-07/s1280x1920/fa91e2a8dd2356b57df130f51c3ad21e85f8b86f.png)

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

## [Wiki](https://github.com/VenoMKO/RealEditor/wiki)


* [Installation and manual](https://github.com/VenoMKO/RealEditor/wiki/Installation-and-manual)
* [Costume GPK files[EN]](https://github.com/VenoMKO/RealEditor/wiki/Costumes-and-their-GPK-files-%5BEN%5D)
* [Accessory GPK files[EN]](https://github.com/VenoMKO/RealEditor/wiki/Accessories-and-their-GPK-files-%5BEN%5D)

### **Create mods**
* [Create a mod(textures)](https://github.com/VenoMKO/RealEditor/wiki/Create-a-mod)
* [Create a composite mod(textures)](https://github.com/VenoMKO/RealEditor/wiki/Create-a-composite-mod)
* [Create a 3D model mod](https://github.com/VenoMKO/RealEditor/wiki/Edit-3D-models)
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
