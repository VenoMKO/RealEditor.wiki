> This guide shows how to add textures if your 3D model has more materials than the original one.

## 1. Create new texture objects
First, create a folder(package) in the GPK to store your textures. Right-click on a folder and press **Create** -> **Package...**.

![s1](https://i.gyazo.com/c0cf46e4a1cd2db3287570e2e58373fb.png)

Then, right-click your folder and press **Create** -> **Texture...**

![s2](https://i.gyazo.com/84690964645dc6a52dd1d55a9583043a.png)

**Important!** When importing a normal map, uncheck the **SRGB** option and turn on **Normal map** checkbox!

![s3](https://i.gyazo.com/1a6517b050b86b0e0fa802ba3e19f99f.png)

## 2. Copy a material instance that will be used to render your textures
Before you copy a material instance, you should know that different materials have different visual properties like translucency or emissive color. These properties are inherited from a parent material.

![MatParent](https://i.gyazo.com/46dea6b4fd96cd19dafcbd6ff59b32f3.png)

For example, `MatTemplet0012A` is a common material with masked transparency controlled by the alpha channel of a diffuse texture. If you want a different material(e.g., translucent), you should find an object(costume, accessory...) with the visual properties you need and copy its material instance instead.

**IMPORTANT!!! Make sure you copy a material instance from a composite GPK!**

To copy, right-click an object and press **Copy**.

![s4](https://i.gyazo.com/cbc40eb1aa8f35a6dad7cf05a21f8afd.png)

Then, right-click a folder you want to paste and press **Paste**.

![s5](https://i.gyazo.com/bbf9cc56b8b4bb42fb9343426bd1687e.png)

## 3. Resolve dependencies (optional)
> **Skip** this step if you don't see the dialog on a screenshot below after clicking **Paste**!

![s6](https://i.gyazo.com/9429ce4cbdfdd25141b6cd953de1bfda.png)

You can see this window when copying an object from a different GPK. The material you are copying depends on textures, and RE does not know what to do with these textures.

In this example, I have custom `MyCustom_diff`, `MyCustom_norm`, and `MyCustom_spec` textures. So I don't want to copy original TERA textures(`PC_Event45_F_A_diff`, `PC_Event45_F_A_norm`, `PC_Event45_F_A_spec`). Instead, I want RE to use my custom textures.

To do that, I need to change Action from **Copy** to **Assign**(triple-click).

![s7](https://i.gyazo.com/23e581f39439a0dd09ef395a467f5162.png)

Next, press **Edit** and select the texture.

![s8](https://i.gyazo.com/37f280e9580f3885c2b6a9cdae5a3b1b.png)

Repeat this for all custom textures you have. If you don't have some textures(e.g., _mask), keep the Action as **Copy** and select a folder to put a copy of the texture into. To do that, press **Edit** and select the destination folder.

![s9](https://i.gyazo.com/60658be8536e908b5347bada6ea9fb2d.png)

Press **OK** when all done.
> **Important!**

> If you see an error regarding unresolved imports, you tried to copy material from a non-composite GPK. You **must** re-open the destination GPK after this error and start again!!! Make sure you copy a material instance from a composite GPK. To find one, press the **Source** button.

## 4. Assign your custom textures to the copied material
> This step is unnecessary if you assigned textures in the previous step.

Select your new material and expand its texture parameters. Change each texture parameter to your custom textures by **clicking a text field** and press the **...** button. In the dialog below, select your custom texture.

![s10](https://i.gyazo.com/510048ac8d999d1028a1a3a5440f8911.png)

Repeat this for every custom texture you have. If you don't have textures for some of the parameters, leave them as is.

![s11](https://i.gyazo.com/502b3735f21413d9c912b64493768df6.png)

## 5. Assign your custom material instance to your 3D model
At this point, your material is ready, but you need to assign it to your 3D model. You can do this when importing your FBX file.

![s12](https://i.gyazo.com/d3e733ba0cd13aa503d70428c0138766.png)

Press **Add** and select your custom material instance and press **OK**. Then, select the row with your custom, double-click the right column, and select your material instance.

![s13](https://i.gyazo.com/f9a603bff99a7b4b23b0b796d7c53b2a.png)

### All done! Just press **OK**.
