# GridMap3D for Blender

### _Check the README for use instructions._

## Currently Implemented Features

* Base 3D grid map assembly from a Collection of meshes.
* Vertex group assignment on placement.
* * _Bug on first cell placement fixed._
* Toggle block/replace overwrites.
* Each face is given a cell_key String layer identifier.
* * Useful if you want to integrate your own operators into the project.
* Materials from pieces transfer to grid map.
* Add tags to pieces for filtering.
* * Tags are attached to the piece library, not the gridmap, so different gridmaps using the same piece collection will have the same tags automatically.
* Click & drag to place/delete/select.
* ~Sets floor grid to cell size.~ _Removed._
* * Still working on a way to visualize without changing the native grid or adding too much bloat.
* Cell selection tool for easy mesh manipulation.



_Future ideas/experimental:_
* Custom workspace
* Map piece generator
* Automatic tags based on fuzzy name search