# For the First Person Character
1. Drag an instance of the "Basic Pickup' prefab in the Prefabs folder into the scene.
![image](https://github.com/Zach-Kolman/Game-Off-2023/assets/18409556/5bf04ffb-48a2-4bdb-a992-6f1b6702b6a4)

2. Fill out the corresponding fields in the game object's "Basic Pickup" component.
* Item Type => Which scriptable object item this pickup represents
* Item Mesh => The game object with the mesh representing the item
* Interact Button => The game object for the interact icon. This is set by default
* Outline Script => The outline script attached to the Item Mesh game object
* Pickup Sound => The audio that plays when you pick up the object
<img width="213" alt="image" src="https://github.com/Zach-Kolman/Game-Off-2023/assets/18409556/c9f6f9bd-f10a-41b6-bdb3-e58516d69801">

3. Place the Interact icon game object at a spot you'd like it to appear on the game object.
<img width="422" alt="image" src="https://github.com/Zach-Kolman/Game-Off-2023/assets/18409556/2cb8cd54-2a5a-491a-87f7-ce73e5af0e88">

4. The item setup is complete.

# For the First Person Character
* Same as for the First Person version, but the Item Layer Mask is used for raycasting to the item. Test Ball is just a sphere to debug mouse position in the scene.