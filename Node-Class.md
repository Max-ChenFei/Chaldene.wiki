## General Properties
* type  
The **unique** type for this node like `numpy.fft.fft`. Use `.` as a separator 
* title

## Geomertric Properties
* pos
* size  
The shape drawing is defined in visual templates. The first time the node add to the graph, the size will be computed and stored in size variables in the node.
When resizing the node, then update the size variable.
When update the node property like add new input or output , should also update the size.
* boundingbox  
The collision detection system always gets a bounding box from the node. The bounding box is the default the pox + size.
## AppearanceStyle
### config
* background color / Fill color
* stroke color
* font color

### Status
* Normal
* Hovered
* Pressed/hold
* Click
* DBClick

## Events
* OnClick
* OnPressed
* OnReleased
* OnHovered
* OnUnhovered