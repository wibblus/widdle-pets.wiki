**Welcome to the WiddlePets API guide!** This mod uses an API system to allow anyone to create their own pets and add them to the game using a separate, add-on mod. This guide will walk through the process of setting up your own custom pet using the API. Ensure that you have Blender (3.6 recommended) and fast64 installed.

***
# The WPets Template
![](https://github.com/wibblus/widdle-pets/blob/main/template/images/template_lineup.jpg)

This template contains four base rigs that can be edited and exported as valid pets. It can be downloaded here from the repo.

There is base rig for: flying (wing), two-legged (2leg), four-legged (4leg), and single-bone (head) pets. Choose the base rig that suits your pet the most (not all bones on the base's armature need to be used.) Each base is sorted into its own collection in the Outliner, so you can hide the ones you aren't using. Once you've chosen a base rig to use, the process is similar to creating a custom character over Mario.

## Rigging your Pet Model
Well, the first step is to actually get the model you're going to use! Once that's in your .blend file, we can begin skinning your pet to the rig! (If you have experience with rigging models in Blender, feel free to skip over this section.)
- Line up the mesh with your chosen base rig. Move it to the same position and facing the same direction.
- Select the base rig's armature and enter Pose Mode. Adjust the bones to align with your own model's joints, wherever needed. Once finished, select 'Apply As Rest Pose' on the sidebar, under 'SM64 Tools'.
- Once aligned, enter Object Mode and select your mesh, then the base mesh, and go to Object -> Join (Ctrl J).
- Enter Edit Mode, 
