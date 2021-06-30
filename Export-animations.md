> A few tips on how to export skeletal animations

### 1. Navigate to an AnimSet or AnimSequence object
You can find most animations under the `Anim` folders across different GPK files.
* If the icon is a **white file with a green arrow**, this object is a shortcut(`ObjectRedirector`) to the animation object, and you need to press the **Source** button to open a package with the source animation object.

![s1](https://i.gyazo.com/3af78999d5805a3c0f814c0b9b6572d5.png)

* A valid animation has a blue puppet icon in the object navigator and the `AnimSet` class.

![s2](https://i.gyazo.com/6fac0bc9de180a3b22d670d9b12a68c0.png)

### 2. Export options
Press the **Export** button to see export options. Animations require a skeletal 3D model to export. RE will try to find one automatically.

Options:
* **Skeleton:** a skeletal mesh to animate. **IMPORTANT! If the skeleton field is empty you need to pick a skeleton to apply animations to. [Guide](https://google.com)**
* **Scale:** scale factor of the skeleton(e.g., 2.0 = 2x times bigger model)
* **Rate:** duration multiplier(e.g., 2.0 = 2x times slower animation)
* **Export geometry:** export geometry that comes with the skeleton
* **Split takes:** export each animation(take) in a separate FBX file
* **Compress:** reduce FBX file size by removing trivial animation keys
* **Resample:** resample the animation to 60 FPS

**Press **Export...** and select where to save your animations**

![s3](https://i.gyazo.com/20de276a8b9fd6703aaa44ac7b87cd26.png)


