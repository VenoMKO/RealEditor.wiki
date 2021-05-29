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

Any package has a table of contents that's shown on the left side of a window and contains two root folder:
1. Folder with the package name: stores all objects of this package.
2. Imports folder: a list of external dependencies required by this package.

On the right side of the window, there is a properties list. It contains various attributes related to the selected object. Some properties have tooltips and descriptions below. RE handles properties automatically, but if you need to change something keep in mind that some properties only represent a state(e.g., changing texture format property won't change the actual texture data).

![](https://64.media.tumblr.com/37032ec956342597a57762e16e6e5989/261176c41b55d77b-07/s1280x1920/fa91e2a8dd2356b57df130f51c3ad21e85f8b86f.png)

**Most common object classes:**
* Package: a simple folder
* Material: describes a shader program
* MaterialInstance(Constant): a copy of a Material with customized parameters
* ObjectRedirector: acts like an alias on your desktop
* StaticMesh: a static 3D mesh(e.g., weapons, building, props)
* SkeletalMesh: a 3D mesh capable of animation(e.g., NPCs, costumes)
* Texture2D: a texture/image object

***

## [Wiki](https://github.com/VenoMKO/RealEditor/wiki)


* [Create a mod(textures)](https://github.com/VenoMKO/RealEditor/wiki/Create-a-mod)
* [Create a composite mod(textures)](https://github.com/VenoMKO/RealEditor/wiki/Create-a-composite-mod)
* [Create a 3D model mod](https://github.com/VenoMKO/RealEditor/wiki/Edit-3D-models)
* [Create a sound mod](https://github.com/VenoMKO/RealEditor/wiki/Export-and-Import-music-and-sounds)

***

* [Export a 3D model](https://github.com/VenoMKO/RealEditor/wiki/Export-a-3D-model)
* [Export Levels, Maps, Dungeons to Unreal Engine 4](https://github.com/VenoMKO/RealEditor/wiki/Export-Levels,-Maps,-Dungeons-to-Unreal-Engine-4)
* [Export/Import sounds and music](https://github.com/VenoMKO/RealEditor/wiki/Export-and-Import-music-and-sounds)
* [Export SpeedTrees](https://github.com/VenoMKO/RealEditor/wiki/Export-trees-foliage(SpeedTree)-3D-models)

***

* [Troubleshooting](https://github.com/VenoMKO/RealEditor/wiki/Troubleshooting)
* [Smartscreen and Antiviruses](https://github.com/VenoMKO/RealEditor/wiki/Smartscreen-and-Antiviruses)
* [Automatic composite mod installation via TMM](https://github.com/VenoMKO/TMM#tmm-tera-mod-manager)
