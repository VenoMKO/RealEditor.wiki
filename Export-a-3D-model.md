> A few tips on how to export and use a 3D model

[Costumes and their GPK files [EN]](https://github.com/VenoMKO/RealEditor/wiki/Costumes-and-their-GPK-files-%5BEN%5D)

### 1. Navigate to a SkeletalMesh or a StaticMesh object
You can find Skeletal meshes in `Skel` folders. Static meshes live in `SM` folders.

* If the icon is a **white file with a green arrow**, this object is an alias(`ObjectRedirector`) to a mesh, and you need to press the **Source** button to open a package with the mesh.

![Screenshot1](https://64.media.tumblr.com/13348a41220f17b51eba86a9b1c215a2/035f8181355b530f-6c/s2048x3072/da71b32baed26ae05f278a2ede7d9db50e331d49.jpg)

* A valid mesh has a blue box icon in the object navigator and the `SkeletalMesh` or `StaticMesh` class. If your skeletal model is displayed as a single quad or triangle, you are trying to export a reference skeleton. Check a model without a `Bone` in its name(e.g., `Popori_F_Bone_skel` -> `Popori_F_skel`).

![Screenshot2](https://64.media.tumblr.com/ea767ae47bbe08ade3d04446cabb56a0/432dd30a69707c63-0c/s1280x1920/0caf82719971e4f1dc42913edb187336b720ec1f.jpg)

### 2. Export the mesh

Press the **Export** button:
* **Geometry and weights** - this option will save a rigged model with its skeleton and a bind pose.
* **Only geometry** - this option saves geometry only.
* Scale - scale factor of the 3D model.
* Export textures - this option exports all textures related to the 3D model.

![Screenshot](https://64.media.tumblr.com/4ad7bbffb2afe5a520f35811bb8bca1e/432dd30a69707c63-08/s1280x1920/ca8ea45f0f8062075fadbbd352de3bba63a0d644.png)

### 3. Open the exported model

RE saves all models as an FBX file. This format is supported by most common 3D editors such as 3ds Max, Maya, Blender, etc. The model includes UVs, normals, tangents, and binormals.

![Screenshot](https://64.media.tumblr.com/b2236c14bb44461b40d620754018dbbe/432dd30a69707c63-35/s1280x1920/bce766b82205675d6ba8bb8c0acb0f8f34e44ce9.jpg)

![Screenshot3](https://i.gyazo.com/5a14675dd579e9aa602e6f19b20fb750.png)