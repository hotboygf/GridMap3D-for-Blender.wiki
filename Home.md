# GridMap3D for Blender

### _Check the README for instructions._

## Currently Implemented Features

* Base 3D grid map assembly from a Collection of meshes.
* Vertex group assignment on placement.
* Toggle block/replace overwrites.
* Each face is given a cell_key String layer identifier.
* Materials from pieces transfer to grid map.
* Add tags to pieces for filtering.

## Features in the Pipeline

* Grid visualization
* Change block/replace to block/replace/off to allow multiple pieces in one cell

## Known Bugs/Errors

1. If you make a second GridMap and go back to edit the first, it might not be recognized.
2. You may get an error that the 'bmesh verts' were deleted upon your _first_ attempt to place a piece with a vertex group assignment. Switching to Object -> back to Edit mode and trying again seems to resolve the issue.

## Future Ideas

* Click & drag to place
* Map piece generator
* ~~Tagging pieces for automatic vx assignment + sorting/filtering~~ ___Done!___
* Batch update vx group / material based on cell ranges