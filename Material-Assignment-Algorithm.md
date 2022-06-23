The inject function will reorder material ids by the following steps.<br>
If it failed to assign materials in proper order, check the steps to understand how it assigns.

## Step1. Compare Slot Names
Mesh assets have slot names for each material slots.<br>
If Blender materials have `slot_name` as custom properties, the addon will use it to assign materials.
![slot_name](https://user-images.githubusercontent.com/69258547/175257004-731ff56d-2c08-443a-9fd5-f08281e9d20b.png)


## Step2. Compare Material Names
If there are unassigned materials, the addon will use material names to assign them.

## Step3. Compare Material Names Removed Suffix
If there are still unassigned materials, the addon will removed suffix (`.xxx`) from material names and try to assign materials.

## Step4. Assign Remains
If there are still unassigned materials, the addon will assign them in the list order.