## Installation
![install](https://user-images.githubusercontent.com/69258547/175916397-9ab5bab4-7523-420e-811d-1a11fddc3cdf.png)

1. Update Blender if you are using Blender 2.7x.
1. Download `blender_uasset_addon_*.zip` from [the releases page](https://github.com/matyalatte/Blender-Uasset-Addon/releases).
1. Launch Blender.
1. Open the `Preferences` window (Edit > Preferences).
1. Select the `Add-ons` tab.
1. Click `Install...`.
1. Select the zip file you downloaded and click `Install Add-on`.
1. Enable the installed addon.

## Import
![import](https://user-images.githubusercontent.com/69258547/175272133-91caeb97-9fdd-40f0-a46d-d9446a0a07fc.png)
1. Open `Uasset` panel
1. Click `Toggle Console` if you want to see the progress
1. Click `Import Uasset`.
1. Select the version of assets from `UE version`.
1. Check `Load Texture` if you want to import texture files.<br>
   \* Texture import will take a long time.<br>
   \* Mesh asset files have no texture data. It needs material files and texture files to import textures.
1. If you will export armatures as fbx, select `Centimeters` from `Scale > Unit Scale`<br>
![unit](https://user-images.githubusercontent.com/69258547/175971893-c4944fb6-dfd7-430c-a92a-cb1a9bcd62aa.png)
1. Select a `.uasset` file.


## Injection
![injection](https://user-images.githubusercontent.com/69258547/175280756-7faa7643-155a-47d7-aa50-b429a55cd23f.png)<br>
The addon supports inject function.<br>
You can mod mesh and skeleton with the following steps.

1. Triangulate your mesh if it has non-triangle faces.
1. Select objects you want to inject.<br>
   (You don't need to join meshes. It will take all selected meshes as an asset.)
1. Open `Uasset` panel
1. Select .uasset file you want to mod from `Select Source File`
1. Select the version of assets from `UE version`.
1. Click `Inject to Uasset`
1. Uncheck `Only Mesh` if you want to mod skeleton
1. Uncheck `Duplicate Folder Structure` if you don't want to make folders
1. Select an output path

But please note that there are some limitations.<br>
- You can't use more materials than ones the original assets have.
- Even if you move bones, the animations may move them to the original positions.
- If you remove bones, the animations may corrupt.
- You can't inject materials and textures with this function.

If you want to make more complicated mods, you should use UE to cook assets.

## Export as fbx
![export](https://user-images.githubusercontent.com/69258547/175324153-d163afcb-75c5-4e5c-a861-c1d0f83b8ecc.png)<br>
You can export selected armatures and meshes as fbx.<br>
It will use the standard export function.<br>
But many export options are fixed to prevent user errors.<br>
Fixed options are as follows.<br>
You can see the description of options [here](https://docs.blender.org/api/current/bpy.ops.export_scene.html)
```
use_selection=True,
use_active_collection=False,
apply_unit_scale=True,
apply_scale_options='FBX_SCALE_NONE',
object_types=set(['ARMATURE','MESH']),
use_mesh_modifiers=True,
add_leaf_bones=False,
primary_bone_axis='Y',
secondary_bone_axis='X',
armature_nodetype='NULL',
bake_anim=False,
axis_forward='-Z',
axis_up='Y'
```