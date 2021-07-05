> A few tips on how to export skeletal animations

### 1. Navigate to an AnimSet or AnimSequence object
You can find most animations under the `Anim` folders across different GPK files.
If the icon is a **white file with a green arrow**, this object is a shortcut(`ObjectRedirector`) to the animation object, and you need to press the **Source** button to open a package with the source animation object.

![s1](https://i.gyazo.com/3af78999d5805a3c0f814c0b9b6572d5.png)

A valid animation has a blue puppet icon in the object navigator and the `AnimSet` class.

![s2](https://i.gyazo.com/6fac0bc9de180a3b22d670d9b12a68c0.png)

### 2. Export options
Press the **Export** button to see export options. Animations require a skeletal 3D model to export. RE will try to find one automatically.

Options:
* **Skeleton:** a skeletal mesh to animate. **IMPORTANT! If the skeleton field is empty you need to pick a skeleton to apply animations to. Guide: [How to find a skeletal mesh for the animation](https://github.com/VenoMKO/RealEditor/wiki/Export-animations#how-to-find-a-skeletal-mesh-for-the-animation)**
* **Scale:** scale factor of the skeleton(e.g., 2.0 = 2x times bigger model)
* **Rate:** duration multiplier(e.g., 2.0 = 2x times slower animation)
* **Export geometry:** export geometry that comes with the skeleton
* **Split takes:** export each animation(take) in a separate FBX file
* **Compress:** reduce FBX file size by removing trivial animation keys. **WARNING! This option may produce rotation/translation errors(shaking). Disable it if you have such issues.**
* **Resample:** resample the animation to 60 FPS
* **Inverse qW:** enable this if an animation has an incorrect orientation(e.g., TransportGate)

**Press **Export...** and select where to save your animations.** 

![s3](https://i.gyazo.com/8f686acb405cbfd3b41ef4695c1cfbe5.png)

&nbsp;
&nbsp;

# How to find a skeletal mesh for the animation
> Animations need a skeleton to export. If you don't have a skeleton in the export options follow this guide.

### 1. Find a 3D model
Close the export options window and open a GPK with a suitable 3D model(e.g., `PC_Event_27A.gpk`). Select a 3D model object(e.g., `PC_Event_27A_Popori_F_Dye_A_Skel`). If the selected object has a file icon with a green arrow press the **Source** button.

![s4](https://i.gyazo.com/969bacf18016cb0e8e075948ff8ab277.png)

### 2. Copy GPK name
Right-click the root folder in the opened window and press **Copy GPK name**

![s5](https://i.gyazo.com/820643f6839783e146b9bddc95943baa.png)

### 3. Set skeleton value
Go back to a window with your animation and press **Export**. In the export options click **Select** -> **Package** -> **Open a composite package...**.

![s6](https://i.gyazo.com/291cb9fdca07d5ae92834c28d704e7a4.png)

Paste GPK name from the previous step and press **Open**. 

Select your 3D model(e.g., `PC_Event_27A_Popori_F_Dye_A_Skel_dup`) in the object navigator and press **OK**.

![s7](https://i.gyazo.com/5dc1dced50ae7c3708b6c6b22f7b5093.png)

### Press **OK** and continue to export the animation. 