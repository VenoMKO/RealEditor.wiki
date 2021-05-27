> Since RE **v.1.80** you can edit **skeletal meshes**(i.e., costumes, NPC, etc.). Static meshes like weapons are not supported yet.

# Work In Progress - the guide is not complete yet

Please, note that editing a skeletal mesh requires its re-rigging. Unfortunately, the rigging topic is way too big and can't be covered by this guide. However, there are tons of various guides online for different 3D editing programs.

### Requirements for a 3D model:
**1. 3D model must consist of triangles**

**2. Each vertex must have only 1 UV coordinate**
> To fix the issue you need to cut the mesh along the UV edge.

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


## Guide
In this guide, I am going to make one of my old modes from 2015 which replaces "Flapping White Butterfly Wings" with the Darkan wings.

### 1. Locate your skeletal mesh
Use the first step of this guide to find your skeletal mesh object: [Export a 3D model](https://github.com/VenoMKO/RealEditor/wiki/Export-a-3D-model). I am using the `Acc_227.gpk` for this guide. In the `Skel` folder find the object and press the **Source** or **Original** button.
> If see an error, press **Windows** -> **Settings** and click the **Rebuild Cache** button. If this won't help, close RE, open TMM, press **Restore original .dat**, and try again.

### 2. Export the rig
Press the **Export** button and select the option **Geometry and weights**. Set **Scale** to 1.0. Save the model as a `rig.fbx` file.

### 3. Export the model
Press the **Export** button again and select the option **Only geometry**. Set **Scale** to 1.0 and save the model as a `geometry.fbx` file.

### 4. Edit the geometry
Open the `geometry.fbx` file in a 3D modeling tool of your choice and do your changes.
> To get the Darkan wings I opened the `Dharkan_B.gpk`, exported the model, and cut off the wings from the body in Maya.

### 5. Rig your model
Open the `rig.fbx` file and add your custom geometry from the `geometry.fbx`. You can try to transfer weights from old geometry to a new one, or just delete the original model that came with the `rig.fbx`. Save the file as a `custom.fbx`. Make sure you turn on options to save/export normals, tangents, and binormals.

### 6. Import the model
Press the **Import** button in the RE and open the `custom.fbx`. Default options should be fine.

![options](https://64.media.tumblr.com/a9a5995815c460320dd5afe45ba37932/cc3c01950f345095-d0/s250x400/d778a6a004dc2774ede46f82715bdbec2d767d8c.jpg)

### 7. Material mapping
A few clarifications:
1. 3D models don't know anything about textures. Instead, models use materials(shaders) and these materials handle textures.
2. Materials are assigned to so-called "material sockets" of the 3D model object. Each material in the FBX file is considered as a socket.

If your model requires more materials you need to copy/dup them and press the **Add** button to add materials.
To change the material mapping select a row and hit enter. Select matching material in the popup list.


