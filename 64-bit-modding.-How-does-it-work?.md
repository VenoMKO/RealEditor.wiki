> Patch 97 introduced us BHS concept of package compositing. With UDKs async loader this gives a nice performance boost but makes modding much harder.

**So what exactly did they do?**

I bet you have seen 200+Mb files in the CookedPC folder. BHS developers collected all objects with there dependencies and put them in individual packages and glued those together. Offsets and packages names were saved to the encrypted mapper file CompositePackageMapper.dat. Composites have a lot of duplicate objects to make loads faster, but this makes it harder for us to find the item we need to mod. Mapping from old-style packages to composites is done via PkgMapper.dat. The CH folder now contains simple handles that can be used to find source objects inside of the composite Hell.

**How can we do mods now?**

RE allows you to extract composite packages and save them as separate files. You can mod these files and patch CompositePackageMapper.dat the way that Tera will load your modded packages instead of originals.

This solution gives you a freedom of naming mod GPKs the way you like and as a bonus, you will always have unmodded package backups. The only modded file would be CompositePackageMapper.dat. So if something goes wrong, you can restore that small file and your client is like a new one.

There are some downsides tho. For starters, any Tera update that involves new client files will override your CompositePackageMapper.dat file disabling all modes at once. Also, mod users will have to patch offsets to install your mods, which is not great, considering they had problems with simple renaming.

I am planning to make an app that will allow anyone to install/update/uninstall mods without manually entering offsets to the mapper file. Just a few clicks and mod is installed. It should make modding much simpler.