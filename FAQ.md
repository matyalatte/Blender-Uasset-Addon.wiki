## Imported a mesh asset, but can't see any meshes.
Maybe the mesh is too big to display.<br>
Open `View` panel and change `Clip End`.<br>
![clipend](https://user-images.githubusercontent.com/69258547/175287336-c390031a-c7c1-4071-bd31-e1e7501ac709.png)

## Cooked uasset with this plugin and UE4, but the asset is invisible in the game.
Maybe a scaling issue of fbx I/O.<br>
[FBX I/O Imports and exports objects with wrong scale transform](https://developer.blender.org/T70161)<br>
<br>
We can avoid the issue with changing unit scale.<br>
Select `Centimeters` as `Unit Scale` in import options.<br>
![unit](https://user-images.githubusercontent.com/69258547/175971893-c4944fb6-dfd7-430c-a92a-cb1a9bcd62aa.png)

## `Load Textures` option won't work.
Mesh assets have no texture data.<br>
So, they need material and texture asset files to import textures.<br>
You can see which assets the addon failed to load in the system console.<br>
![systemconsole](https://user-images.githubusercontent.com/69258547/175285816-52c623c5-2b2a-40ea-8cf9-e2d7c375e313.png)<br>

If it succeeded in loading material files, you can also see the texture paths as custom properties of materials.<br>
![customproperties](https://user-images.githubusercontent.com/69258547/175285813-8ed02fc4-bbf7-4618-8cd7-59c19294673c.png)<br>

## Got `Can not add material slots.` error.
You can't inject more materials than ones the original asset has.<br>

## Injected a mesh, but it seems to fail to inject textures.
Because the inject function won't mod texture data.<br>
You need to use other tools (like [my texture tool](https://github.com/matyalatte/UE4-DDS-Tools)) to mod texutre files.

## Injected a mesh, but it seems to fail to assign materials.
I wrote down how it assign materials.<br>
[Material Assignment Algorithm · matyalatte/Blender-Uasset-Addon Wiki](https://github.com/matyalatte/Blender-Uasset-Addon/wiki/Material-Assignment-Algorithm)<br>
You can change material names and slot names to reorder the materials.
