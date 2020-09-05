> Patch 97 introduced us BHS concept of package compositing. With UDKs async loader, this gives a good performance boost but makes modding much harder.

**So what exactly did they do?**

I bet you have seen 200+Mb files in the CookedPC folder. BHS developers collected all objects with there dependencies and put them in individual packages and glued those together. Offsets and package names were saved to the encrypted mapper file CompositePackageMapper.dat. Composites have a lot of duplicate objects to make loads faster, but this makes it harder for us to find the item we need to mod. Mapping from old-style packages to composites is done via PkgMapper.dat. The CH folder now contains simple handles that can be used to find source objects inside of the composite Hell.

**How can we do mods now?**

RE allows you to extract composite packages and save them as separate files. You can mod these files and patch CompositePackageMapper.dat the way that Tera will load your modded packages instead of originals.

This solution gives you freedom of naming mod GPKs the way you like, and as a bonus, you will always have unmodded package backups. The only modded file would be CompositePackageMapper.dat. So if something goes wrong, you can restore that small file, and your client is like a new one.

There are some downsides tho. For starters, any Tera update that involves new client files will override your CompositePackageMapper.dat file disabling all modes at once. Also, mod users will have to patch offsets to install your mods, which is not great, considering they had problems with simple renaming.

I am planning to make an app that will allow anyone to install/update/uninstall mods without manually entering offsets to the mapper file. Just a few clicks and mod is installed. It should make modding much simpler.

**Engine changes**

Here is a list of improvements Tera got from updating to a newer UDK version:
* DX11 with multithreaded rendering
* Tessellation _(Not used by BHS)_
* DOF, SSAO, Translucency, and Motion blur improvements
* Shader Model 5 support _(Not utilized by BHS yet)_
* Async file loader
* SpeedTree 5 _(32-bit Tera was using SpeedTree 4 RT released in 2005 or something)_
* Foilage improvements
* Texture cache
* Per package texture pre-allocations
* ULevel streaming update
* Tone Mapper _(I don't think Tera developers use it tho)_
* 32-bit skeletal mesh index buffer _(Old Tera used 16-bit buffer, tho I haven't checked if they switched to unsigned int buffer)_
* Cross-level references _(I dought BHS uses this feature. In 32-bit client cross-level refs were achieved by a custom S1StreamingLevel setup)_