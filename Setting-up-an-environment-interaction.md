# For the First Person Controller
1. Drag an instance of the "Environment Interaction" prefab from the Prefabs folder, into the scene
<img width="352" alt="image" src="https://github.com/Zach-Kolman/Game-Off-2023/assets/18409556/831a12a9-9eda-4e3f-9e7e-51024f5f50ef">

2. Fill out the Environment Interaction component
* Interact Button is already set
* Needed Item is the item scriptable object needed for that interaction
* Event To Execute is what you want to happen when the player interacts with the environment interaction. This could be playing an animation, enabling or disabling an object, setting a script's variable, etc.
* Adjust the Box Collider as needed for this particular environment interaction
<img width="220" alt="image" src="https://github.com/Zach-Kolman/Game-Off-2023/assets/18409556/bbe38e9a-286f-429d-89c2-5d13f356f283">

3. The environment Interaction is now set up and ready to be used.

# For the Point n Click Controller
1. Same as the setup for the First Person version, with a couple changes
* Usable Layer Mask is the layer the item to pickup is on
* Outline Script is a List of game objects with an Outline script meant to be toggled by the cursor\
* Agent is the navmesh agent attached to the Point n Click Character

2. The setup is now complete.