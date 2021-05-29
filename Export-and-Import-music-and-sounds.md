Tera stores it's music in the `S1Game\CookedPC\Sound_Data` folder.

## How to import sounds/How to create a sound mod:

Most of the sounds require composite modding. You can use the texture guide here: [Create a mod](https://github.com/VenoMKO/RealEditor/wiki/Create-a-mod).
> P.S. some specific sounds may be found by searching the SoundNodeCue objects.

## How to export sounds:

### 1. Navigate a SoundNodeWave object
* If the icon is a **white file with a green arrow**, this object is an alias(`ObjectRedirector`), and you need to press the **Original** or **Source** button to open the actual sound object.

![Screenshot1](https://64.media.tumblr.com/bbae6211ce82290f8f520e62cf61fccd/e97a4581f720f8dc-5e/s1280x1920/e91861adfee398415b02a7a1d4a23fe2b2fc231e.jpg)

* A valid sound object has a blue note icon in the object navigator and the `SoundNodeWave` class.

![Screenshot2](https://64.media.tumblr.com/bd9d12c817e9ea3a828c350ffcf724a3/e97a4581f720f8dc-96/s1280x1920/fbdc07ec38f54c156e3c6b323c838b421ec85dce.jpg)

### 2. Export the object

Press **Export** and save the object as an OGG file.
