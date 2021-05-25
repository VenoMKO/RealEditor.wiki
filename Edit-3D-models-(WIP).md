> Since RE v.1.80 you can edit **skeletal meshes**(i.e., costumes, NPC, etc.). Static meshes like weapons are not supported yet.

# Work In Progress - the guide is not complete yet

Please, note, that editing a skeletal mesh requires its re-rigging. The rigging topic is way too big and can't be covered by this guide., but there are tons of various guides online for different 3D editing programs.

**Requirements for a 3D model:**
1. 3D model must consist of triangles
2. Each vertex must have only 1 UV coordinate
3. All geometry parts of a 3D model must be merged into a single logical node (except the skeleton)
4. Texture coordinates must be in the first UV channel
3. Rig must use classic linear skin with up to 4 bones/weights per vertex
4. Skeleton must be exported by RE with the scale set to 1.0
5. Skeleton must be in a bind pose. (RE creates one when you export a model with weights)
6. The Dummy_root bone of costumes and NPCs should not have weights