# Harness Asset Setup

This page is for information and setup of my harness asset available for purchase on gumroad.  
> Some amount of experience with unity is expected but I try to be as thorough as possible.

> Images used in these docs were taking with the rantichi in mind. It will mostly be the same for other models but some things might be missing or look a little different.

If you still got questions or need help with the asset you can find me in my discord server linked on the [home page](./Home).

## Included Files

- 2 variants of the harness. (Possibly more for stuff like tail and no tail)
  - Single material. *(Recommended)*
  > More optimized and what the example materials are designed for. Should be used unless you have very specific material needs.
  - Four separate materials.
- 4 quest compatible example materials. *(Recommended)*
- 1 poiyomi material with 4 presets.
- All textures as PSD files.
- Substance Painter file.

## Armature Merging

There's two ways to attach the harness to your avatar.

- [Blender](#Blender) *(Recommended)*
  - Lower final bone count.
  - Less cluttered hierarchy afterwards.
- [Unity](#Unity)
  - Pretty much only if you don't have/want to install Blender.

### Blender

1. Import your model along with your harness using default import settings.
    > Both should be in `.fbx` format. You'll find the harness fbx in the `Meshes` folder. There will be more than one variant to choose from. If you're unsure just go with the single material one.

    ![Blender FBX Import](img/Harness/Blender-Import.png)
2. Select the harness in the hierarchy and go to the modifiers tab.

    ![Blender Midifiers Tab](img/Harness/Blender-Modifiers.png)
3. Drag the `Armature` of your model into the `Object` field.

    ![Blender Armature Switching](img/Harness/Blender-Armature-Switching.png)
4. Hold Shift while clicking and dragging the harness under the same armature as your model then delete the leftover armature.

    ![Blender Reparent Mesh](img/Harness/Blender-Reparent-Mesh.png)
5. Export the model as `.fbx` back into your unity project. Make sure to **disable** `Add Leaf Bones` under `Armature` in the export settings.
    > In case you save the model as a new `.fbx` file don't forget to mirror the import settings of the old file.

    ![Blender FBX Export](img/Harness/Blender-Export.png)
6. Move on to [Material Customization](#Material-Customization).

### Unity

1. Drag your harness into the scene from the `Prefabs` folder.
2. Scale and align it with your avatar.
    > Should have the same transform values as your avatar.
3. Right click the harness and click `Unpack Prefab Completely`.

    ![Unity Unpack Prefab](img/Harness/Unity-Unpack-Prefab.png)
4. Drag the `Harness` into your avatars root and the `Armature` into your avatars `Armature`.

    ![Unity Merge Rig](img/Harness/Unity-Rig-Merging.png)
5. Drag each bone from the newly added `Armature` into the bone with the same name from your avatars.

    ![Unity Transfer Bones](img/Harness/Unity-Bone-Transfer.png)
6. The harness will already have the **Rainbow** material on but move on to [Material Customization](#Material-Customization) for how to customize it.

## Material Customization

There's 4 example materials included with the harness using a quest compatible shader. These are recommended to be used but a Poiyomi material is also included using the preset system just in case you'd heavily prefer it.

- [VRC Mobile](#VRC-Mobile) *(Recommended)*
- [Poiyomi](#Poiyomi)

The different materials are as follows:

- [Color](#Color)
- [Gradient](#Gradient)
- [Rainbow](#Rainbow)
- [Texture](#Texture)

### VRC Mobile

1. Pick whichever material you'd like from the `Materials` folder and drag it into the `Harness` material slot.
2. Done!

### Poiyomi

1. Pick one:
    - Drag the included `Poiyomi Material` into the `Harness` material slot.
    - Create a new Poiyomi material and put it into the `Harness` material slot.
2. Open the `Presets` menu in the top left of the material and choose whichever preset you'd like under `Nanolight/Harness` then apply.

    ![Poiyomi Presets](img/Harness/Poiyomi-Presets.png)
3. Done!

## Changing Colors and Textures

To adjust the included textures you need some kind of photo editing software. Photoshop is obviously recommended as that's what the textures were made in. A Substance Painter file is also included for your convencience in case you'd rather use that. For these examples I'll be going over how to do it in Photoshop.
> If you don't have photoshop and can't save the files back into `.psd` you can just save them as a new `.png` file. But make sure to mirror the import settings that the old textures had.

### Color

1. Open the `BaseColor_Color` and `Emission_Color` textures.
    > These will be be very low resolution but that's intended.
2. Go to the layer under the `Color Strap` and change its fill color to whatever you want for both files.
3. Save both and go back into unity to see your new textures.

### Gradient

1. Open the `BaseColor_Gradient` and `Emission_Gradient` textures.
2. Go to the layer under the `Color Strap` and open its fill menu.
3. Double click any color square you'd like to change the color of and change them. You can also move the squares and add new ones by double clicking a clear area.
4. Make sure to do the same adjustment to both files then save both and go back into unity to see your new textures.

### Rainbow

This just uses the Gradient method above to create a rainbow. No real point in customizing it.

### Texture

1. Open the `BaseColor_Texture` and `Emission_Texture` textures.
2. If you'd only like to change the color, go to the `Hue/Saturation` layer and change the `Hue`.
3. To add your own custom texture, disable the `Hue/Saturation` and `Black & White` layers along with the `Star Sky` layer.
4. Drag your texture into the artboard and adjust the scale and size to your liking. Also make sure its layer is under the `Color Strip` folder.
5. Do the same adjustment to both files then save both and go back into unity to see your new textures.

> You can use the `Hue/Saturation` and `Black & White` layer trick on a custom texture too if you'd like to customize its color.

## Misc

- The harness has full support for blendshapes. Don't forget to adjust them and/or add them to your animations if necessary.
- The scrolling effect that's shown in promo videos is quest compatible! You can read about how to set it up in the [advanced setup](#Texture-Scrolling) section

## Advanced Setup

### UV Map Explanation

To allow for the best possible optimization while still making good looking effects possible, careful attention was put into the UV map.

The UV is split up into 4 sections with different size ratios to each other.

`4:2:1:1`
> Colored Strap | Dark Strap | Plastics | Metallics

![harness UV](img/Harness/Harness-UV.png)
> Using the `BaseColor_Rainbow` texture as an example.

The Colored Strap portion is laid out so that the color at the top will gradually move along the harness from a central point like the chest, down to the legs or other ends. The other 3 sections are all the same color allowing for you to use a Y tiling offset on the texture to make the colored strap scroll along the straps.

### Texture Scrolling

To have your textures scroll you need to have a custom FX controller. You also need to be using the VRC Mobile materials provided with your harness.

1. Create a new layer in your FX Controller. Make sure to set its weight to 1.
2. Right click and add a new animation state then drag the included `Harness Texture Scroll` animation into it's `Motion` field.
3. To change the speed, change the `Speed` value of the animation state.
4. Done!
    > You could also make it a toggle by putting the animation file into the `On` state of your toggle.
