Since RE **v.1.80** you can edit **skeletal meshes**(i.e., costumes, NPC, etc.). Static meshes like weapons are not supported yet.
> By edit, I mean that you can modify existing 3D models and import new models from other games or your own meshes.

Please, note that editing a skeletal mesh requires its re-rigging. Unfortunately, the rigging topic is way too big and can't be covered by this guide. However, there are tons of various guides online for different 3D editing programs.

# Table of contents
* [Video guide](https://github.com/VenoMKO/RealEditor/wiki/Edit-3D-models#video-guide)
* [Requirements for a 3D model](https://github.com/VenoMKO/RealEditor/wiki/Edit-3D-models#requirements-for-a-3d-model)
* [FAQ](https://github.com/VenoMKO/RealEditor/wiki/Edit-3D-models#faq)
* [How to add materials(textures)](https://github.com/VenoMKO/RealEditor/wiki/Edit-3D-models#how-to-add-new-materials)
* [Troubleshooting](https://github.com/VenoMKO/RealEditor/wiki/Edit-3D-models#troubleshooting)
* [Accessory GPKs[EN]](https://github.com/VenoMKO/RealEditor/wiki/Accessories-and-their-GPK-files-%5BEN%5D)
* [Costume GPKs[EN]](https://github.com/VenoMKO/RealEditor/wiki/Costumes-and-their-GPK-files-%5BEN%5D)

# Video guide

[![YouTube video](https://64.media.tumblr.com/a11111fe545586f541562a876a4bd002/bf2a5a8b32629ef1-43/s2048x3072/218666eeaaa64ef7cdd4cac359cf89948ec0b924.jpg)](https://www.youtube.com/watch?v=QLbwkZPq-6Y "YouTube video")

# Requirements for a 3D model:
**1. 3D model must consist of triangles**

**2. Each vertex must have only 1 UV coordinate**
> To fix the issue, you need to cut the mesh along the UV edge.

![uvs](https://64.media.tumblr.com/7f3681acc2fffc580b1349ac2880086f/1e168b5c0de35be6-e1/s1280x1920/301a7c4ab49f2512e17585a822587c3c80232029.jpg)

**3. All geometry parts of a 3D model must be merged into a single logical node (except the skeleton)**

![parts](https://64.media.tumblr.com/4d6735736fb4f59ae3ac16a2ccda757d/1e168b5c0de35be6-a5/s1280x1920/a03a4d81f024b6d3fc1ffde5bdc17a067db5b383.jpg)

**4. Texture coordinates must be in the first UV channel**

**5. Rig must use classic linear skin with up to 4 bones/weights per vertex**

**6. Skeleton must be exported by RE with the scale set to 1.0**

**7. All active bones from the imported skeleton must exist in the GPK 3D model**
> This is a temporary limitation. I am working on a workaround.

![bones1](https://64.media.tumblr.com/7fd98be096cc03923f4efe912fb0860a/24e6f96c988d1c5c-7a/s540x810/6381cc2a36f987b4c9b368858da3a2f080b09681.jpg)

![bones2](https://64.media.tumblr.com/3f5f94b4737afd90383e0be6d33fff99/24e6f96c988d1c5c-47/s540x810/3a2942eba360ec474cd4e16f392182bf58c2048a.jpg)

![bones3](https://64.media.tumblr.com/93ed6876d8251cfce638a18e2ff4e5aa/24e6f96c988d1c5c-8f/s540x810/8079cf8e40e28678db946eafaa1f3801bfc230f4.jpg)

**8. Skeleton must be in a bind pose. (RE creates one when you export a model with weights)**

**9. The Dummy_root bone of costumes and NPCs should not have weights**

***

# FAQ
* Can I replace the 3D model with one from another game?
* * Yes, but you will need to rig it to Tera skeleton.
* What can I change?
* * Any skeletal mesh. For example costumes, accessories, faces, hair, tails, mounts, pets, and more.
* Can I change a weapon model?
* * No, not yet.
* Can I remove or add some parts to the model?
* * Yes.
* Can I add particles or FX to the model?
* * No.
* My 3D model needs more textures. How do I add them?
* * Check this: [How to add new materials](https://github.com/VenoMKO/RealEditor/wiki/Edit-3D-models#how-to-add-new-materials)
* Can I make the model bigger/smaller?
* * You can't scale the skeleton, but you can change the geometry.
* Can I edit animations?
* * No, not yet.
* Can I swap different 3D models?
* * Yes, as long as models' skeletons match. Otherwise, you will have to re-rig the models.
* Can I edit/remove collisions from a model?
* * No.
* Will other players see my custom model?
* * No.


# How to add new materials

### A few clarifications:
1. 3D models don't know anything about textures. Instead, models use materials(shaders), and these materials handle textures.
2. Materials are assigned to so-called "material sockets" of the 3D model object. Each material in the FBX file is considered a socket.

**1. Prepare all textures(diffuse, specular, normal, etc.)**

**2. Right-click a package(folder) in the object navigator and press **Add** -> **Texture**.**

> To import a normal map, make sure you've unchecked the **SRGB** flag, and check the **Normal** checkbox.

**3. Find a suitable material instance in any composite package and copy it to your composite GPK. When mapping objects, select your textures from the previous step.**

> Pay attention to the **Parent** property of material instances. This property specifies a parent material of the material instance and affects its behavior like if the object has transparency or it's translucent, emissive, you name it.

> ![MatParent](https://i.gyazo.com/46dea6b4fd96cd19dafcbd6ff59b32f3.png)

The most common material for character models is the **MatTemplate0012A**. It supports masked transparency. If you need a translucent object, you might find the **MatTemplate0012B** useful. Alternatively, find an item in Tera that looks like you want and copy it.

> **Important!** You generally don't want to copy objects of the **Material** class! Instead, copy objects of the **Material Instances** class.

To add your own textures right-click a package(folder) and click **Add** -> **Texture**. You can change copied **Material Instance** textures to your own by changing its **Texture Parameters**:

![MatObj](https://i.gyazo.com/87885477099e4f0c8ecc19c1f8e410f2.png)

# Troubleshooting

### **Error: Your model has no skeleton/rig. Skeletal mesh must be rigged to a skeleton, exported by Real Editor.**
* Looks like you are trying to import a static mesh to a skeletal mesh object. Export the skeletal mesh with weights and rig your model to the skeleton.

### **Error: The imported FBX scene has no geometry rigged to the skeleton!**
* The FBX file has no geometry at all, or it's not bonded to the skeleton. A skeletal mesh must have at least 1 or 2 triangles bonded to the skeleton.

### **Error: The imported 3D model contains polygons with more than 3 vertices. Tera supports only triangular polygons.**
* You need to triangulate your mesh. Keep in mind that after changing geometry, the rig may stop working, and you might need to re-rig the model.

### **Errors regarding bone position or orientation**
* Make sure you use the same skeleton as the target skeletal mesh
* Check if your model is not in a bind pose, created by RE

### **Error: Can't copy the import object: ...**
* This error means that you tried to copy something from a non-composite GPK. You must re-open the GPK you've tried to paste the object into. After that, copy an object from a composite package by clicking the **Source** button and **Copy**.

### **RE crashes when saving a modded GPK**
* This may happen if you didn't uncheck the **Disable texture caching** option in the **Save options** dialog.

### Tera crashes
* Remove the mod from TMM, press **Restore original .dat**, add the mod, and try again
* Crash may be caused by copy-pasting materials. Try to remove the mod, restart RE, and import the 3D model again. But don't copy-paste materials. If this helps, try to paste materials one by one.

### **Custom 3D model won't appear in the game**
* Open a package with the 3D model and press **Source**
* Right-click the object in object navigator and press **Bulk import...**
* If the object name has "_dup" suffix, remove it, and press **Search**
* Press **Add** and **Continue**. Select a folder to extract GPK packages.
* Import your 3D model to each of the extracted GPKs
* Create a mod file with all of the modded GPKs

### **Players, NPCs, Teleports, disappear when you come near them**
* Your models' **Dummy_root** bone has weights. Re-rig your model so that the bone has no weights.

### **Parts of the model have no textures and lit with a solid color**
* Most likely, the problematic parts of the model have no UVs in the first channel. Ensure that all UVs are in the first channel, and if not, copy them to the first channel.

### **The model has black strips between UV shells**
* The black vertices have 2 or more UV coordinates. Tera supports only 1 UV per vertex. To fix the issue, you need to cut your model so that each vertex will have only 1 UV. See par. 2 of the [Mesh Requirements](https://github.com/VenoMKO/RealEditor/wiki/Edit-3D-models/#requirements-for-a-3d-model).

### **There are seams between symmetrical parts of the model**
* Make sure you've imported the model with normals
* Check the **Binormal sign by UV** checkbox in the import options
* Move UV shell of the right part of the mesh to the U1.0 - U2.0 space(to the right by 1.0)
![img](https://64.media.tumblr.com/c402251806f490eba42ded74ac9c1a82/8034532e0d8a1e95-58/s1280x1920/8c86c3fc133c12f589c9e0694118372e90b7750d.jpg)

### **If you have other issues**
* You can contact me via Discord or Tumblr. Please, include screenshots and any other details like GPK names.
* Discord Yupi#9153 
* [Tumblr](https://yupimods.tumblr.com/)
 