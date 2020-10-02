> A few tips on how to export and use a 3D model

### 1. Navigate to a SkeletalMesh or a StaticMesh object
You can find Skeletal meshes in `Skel` folders. Static meshes live in `SM` folders.

* If the icon is a **white file with a green arrow**, this object is an alias(`ObjectRedirector`) to a mesh, and you need to press the **Source** button to open a package with the mesh.

![Screenshot1](https://64.media.tumblr.com/13348a41220f17b51eba86a9b1c215a2/035f8181355b530f-6c/s2048x3072/da71b32baed26ae05f278a2ede7d9db50e331d49.jpg)

* A valid mesh has a blue box icon in the object navigator and `SkeletalMesh` or `StaticMesh` class. If your skeletal model is displayed as a single quad or triangle, you are trying to export a reference skeleton. Check a model without a `Bone` in its name(e.g., `Popori_F_Bone_skel` -> `Popori_F_skel`).

![Screenshot2](https://64.media.tumblr.com/f60db765a43e0879fcb5ffef709d1b90/6986bd27821ce1e6-56/s2048x3072/8a47593147ff7404c77b0d4e615d1463a729bb4f.jpg)

### 2. Export the mesh

Press the **Export** button. 
Skeletal meshes have two options:
* Export rigged geometry - this option will save a rigged model with its skeleton, and a bind pose.
* Export geometry - this option saves geometry only.

Static meshes have no options available since they don't have a rig.

### 3. Open the exported model

RE saves all models as an FBX file. It's supported by most 3D editors such as Blender, 3ds Max, Maya, etc. The model includes UVs, original normals, tangents, and binormals.

![Screenshot3](https://64.media.tumblr.com/7b79efddb173890d52c945a3d6349a22/d0a200a26a1c58e0-a2/s1280x1920/f05afc681e3b29eee5aa57e2f47ccbd760922f45.jpg)