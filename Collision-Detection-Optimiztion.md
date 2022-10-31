register the collidable objects into the collision system, here just also register the node bounding box and slots. The reason is that the slot is outside of the node like the Blender, but I would argue we can also use a large bounding box and then detect sub child component. Otherwise, each node will have more than 4 slots, then the complexity will increase more.

We can register the bounding box of the node and then some bouding box inside. Each bounding box represent one collidable elements like slots, like the border.


## Methods
* IsPointInRect
* GetElementAtPos
* addCollsionRect
* UpdateCollsionRect
* GetNodesinRect (used for marquee selection and comment)
## Update the bounding box when needed

## KD tree for fast collision detection