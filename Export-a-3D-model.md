> A few tips on how to export and use a 3D model

### 1. Navigate to a SkeletalMesh or a StaticMesh object
You can find Skeletal meshes in `Skel` folders. Static meshes live in `SM` folders.

* If the icon is a **white file with a green arrow**, this object is an alias(`ObjectRedirector`) to a mesh, and you need to press the **Source** button to open a package with the mesh.

![Screenshot1](https://64.media.tumblr.com/13348a41220f17b51eba86a9b1c215a2/035f8181355b530f-6c/s2048x3072/da71b32baed26ae05f278a2ede7d9db50e331d49.jpg)

* A valid mesh has a blue box icon in the object navigator and the `SkeletalMesh` or `StaticMesh` class. If your skeletal model is displayed as a single quad or triangle, you are trying to export a reference skeleton. Check a model without a `Bone` in its name(e.g., `Popori_F_Bone_skel` -> `Popori_F_skel`).

![Screenshot2](https://64.media.tumblr.com/f60db765a43e0879fcb5ffef709d1b90/6986bd27821ce1e6-56/s2048x3072/8a47593147ff7404c77b0d4e615d1463a729bb4f.jpg)

### 2. Export the mesh

Press the **Export** button. 
Skeletal meshes have two options:
* Export rigged geometry - this option will save a rigged model with its skeleton and a bind pose.
* Export geometry - this option saves geometry only.

Static meshes have no options available since they don't have a rig.

### 3. Open the exported model

RE saves all models as an FBX file. It's supported by most 3D editors such as Blender, 3ds Max, Maya, etc. The model includes UVs, original normals, tangents, and binormals.

![Screenshot3](https://64.media.tumblr.com/7b79efddb173890d52c945a3d6349a22/d0a200a26a1c58e0-a2/s1280x1920/f05afc681e3b29eee5aa57e2f47ccbd760922f45.jpg)

### 4. Export textures

To export all textures used by the mesh, open the FBX file, and check a list of the model materials (Maya: Windows->Rendering editors->Hypershade).

![Screenshot4](https://64.media.tumblr.com/d2b1c8713a4b0f4e438210c602fd349e/102d8daaf9380a36-c9/s2048x3072/07e15c50176fbe23cdd878eef798cab948d148f3.jpg)

In the screenshot, there is one mesh material, `UnderWear00_Popori_F_MI_1`. Find this material in a GPK file and check the **Texture Parameter Values** property. This property contains a list of all texture parameters of the material. To export a texture, click on a **Parameter Value** field and press the **...** button. In the opened window, click the **Show** button. Press **Export** in the texture editor.

![Screenshot5](https://64.media.tumblr.com/2ab17d33464be76f3caec77c62729ebc/491474ac4a45c335-bc/s2048x3072/272df3c4c9ff37f8c62915877b942e7cb1987bf0.jpg)