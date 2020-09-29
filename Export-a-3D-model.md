> A few tips on how to export and use a 3D model

### 1. Navigate to a USkeletalMesh object
At the moment, RE can export skeletal meshes(e.g., costumes) only. Static meshes(e.g., weapons) coming soon.
You can find Skeletal meshes in `Skel` folders. 

* If the icon is a **white file with a green arrow**, this object is an alias(`ObjectRedirector`) to a mesh, and you need to press the **Source** button to open a package with the mesh.

![Screenshot1](https://64.media.tumblr.com/13348a41220f17b51eba86a9b1c215a2/035f8181355b530f-6c/s2048x3072/da71b32baed26ae05f278a2ede7d9db50e331d49.jpg)

* A valid mesh has a blue box icon in the object navigator and `SkeletalMesh` class.

![Screenshot2](https://64.media.tumblr.com/1bb7b38685d7d5bb93594f1c58cf5ad9/035f8181355b530f-37/s2048x3072/96d37e6574c5a1677e370e193f725d3c0217e08f.jpg)

Right now it is not possible to preview a 3d model in the app. This feature will come soon.

### 2. Export the mesh

Press the **Export** button. There are two options:
* Export rigged geometry - this option will save a rigged model with its skeleton, and a bind pose.
* Export geometry - this option saves geometry only.

### 3. Open the exported model

RE saves all models as an FBX file. It's supported by most 3D editors such as Blender, 3ds Max, Maya, etc. The model includes UVs, original normals, tangents, and binormals.

![Screenshot3](https://64.media.tumblr.com/7b79efddb173890d52c945a3d6349a22/d0a200a26a1c58e0-a2/s1280x1920/f05afc681e3b29eee5aa57e2f47ccbd760922f45.jpg)