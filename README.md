# Retarget 
Retarget it's a Fork of Expy Kit (https://github.com/pKrime/Expy-Kit) and Animaide (https://github.com/aresdevo/animaide) since v2.0.0 with many new feature (COMPATIBLE ONLY WITH BLENDER 5 AND HIGHER VERSIONS).
It is a retargeting tool, with many presets (Mixamo, Unreal, Vroid, MMD, Auto Rig Pro, Rigify, CloudRig, etc.) to make the task easier. You can add your own preset in the N-panel

# TUTO
- https://www.youtube.com/playlist?list=PLdUXkJ3Y-ZqGYr9qKwNFjUItzbfWL3Has

# Blender Extension
- https://extensions.blender.org/add-ons/retarget/

# LOCATION

It can be found in the context menu (right click) 

# PREVIEW


![Picture](https://github.com/KBSBAUDRICE/Retarget/blob/main/Image/pie%20menu.png)

![Picture](https://github.com/KBSBAUDRICE/Retarget/blob/main/Image/Image%20du%20presse-papiers.jpg)

![Picture](https://github.com/KBSBAUDRICE/Retarget/blob/main/Image/AnimAide.png)

![Picture](https://github.com/KBSBAUDRICE/Retarget/blob/main/Image/animaide_f.png)

![Picture](https://github.com/KBSBAUDRICE/Retarget/blob/main/Image/action%20manager.png)

---------------------
# FEATURES
----------------------
# Animaide

- CurveTools
- AnimOffset
- KeyManager


# Binding

 - Bind to Active Armature
 - Unbind Armature
 - Apply/disable/Remove constraints

# Apply

 - Apply As Rest Pose, align the mesh to the new rest pose and fix the action
 - Apply Scale / Create Scale Offset ( AND FIX THE ANIMATION)
 - Apply Rotation

# Bone

 - Align Bones
 - Renames Bones (rig convertion)
 - Select Constrained Controls (Select bone)
 - Add Root Bone


# Animation

 - Action Range to Scene
 - Bake Constrained Actions ; "Include similar actions" allow you to bake multiple actions at once
 - Follow Path (Root Motion)
 - Import (Fbx, glTF)
 - Mirror Support
 - Transfer Root Motion

# CleanUp

 - Adjust Animation (performs the mirror/reversed version of the action, etc..)
 - Fix The Foot
 - Clean Fcurves, Delete empty Fcurve and unnecessary keyframes

# Rigging

 - Reset Transform
 - Surface Rig: Quickly add a rig on the surface of a mesh and on grease pencil
 - Merge Head/Tail

# CloudRig

 - Humanoid Rig to CloudRig (convert any humanoid rig to CloudRig) (CloudRig addon must be installed)
 - Bind to Active CloudRig Metarig (Any rig to CloudRig) (CloudRig addon must be installed)

# Rigify

 - Extract Metarig (convert any humanoid rig to Rigify) (Rigify addon must be activated)
 - Bind to Active Metarig (Any rig to Rigify) Rigify addon must be activated)
 - Rigify Game Friendly


# Action Manager
For managing actions in Blend files and in the Asset Library. It offers 5 modes; see this tutorial for more information. https://www.youtube.com/watch?v=HlopX-kV9HI

# FAQ

- CurveTools allows you to modify selected keyframes even if they are not visible in the dope sheet editor or graph editor.

- This addon does not support Expy kit preset, you must make changes of the second line  (preset file) from
   "skeleton = bpy.context.object.data.expykit_retarget " to "skeleton = bpy.context.object.data.retarget_retarget"

# Special Thank

- pKrime for Expy-Kit
- aresdevo for animaide
- Pullusb for Surface Rig


# Support Me

https://ruyraeam.mychariow.shop/prd_mi16tx
