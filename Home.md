# GridMap3D for Blender

### _Check the README for use instructions._

## Currently Implemented Features

* Base 3D grid map assembly from a Collection of meshes.
* Vertex group assignment on placement.
* Toggle block/replace overwrites.
* Each face is given a cell_key String layer identifier.
* Materials from pieces transfer to grid map.
* Add tags to pieces for filtering.
* Click & drag to place/delete.
* Sets floor grid to cell size.


## Known Bugs/Errors

1. If you make a second GridMap and go back to edit the first, it might not be recognized.
2. You may get an error that the 'bmesh verts' were deleted upon your _first_ attempt to place a piece with a vertex group assignment. Switching to Object -> back to Edit mode and trying again seems to resolve the issue.


## In the Pipeline

* Proper grid visualization that changes with Z level.
* Change replace/block with replace/block/off.

_Future ideas/experimental:_
* Custom workspace
* Map piece generator