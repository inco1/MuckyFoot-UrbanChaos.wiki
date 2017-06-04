**Editor** has multiple modules. We can clearly see them in _LevelEd.cpp_:
* TestMode
* PaintMode - _PaintTab.cpp_, used to place textures from texture pages. Here we can see how textures are grouped in .txc files (pages for world textures, shared textures, textures for prims, people, etc)
* PrimMode - used to edit primitives and place them on the map
* LightMode - placing lights around the level, uses _LightTab.cpp_. Maybe has connection with **ledit**
* BuildMode - _BuildTab.cpp_, placing buildings, ladders, cables, everything geometry related aside from prims. Seems to be more complete than SewerMode, which also explains why retail version has an empty _sewer_ folder
* MapEdMode - map editor, most likely uses _MapEdTab.cpp_. Contains 3 axis, vertical slider, painting, block marking, copying blocks, WibbleMap?, making the map flat, editing rooftops and textures
* HmMode - _A simple editor for putting HM stuff around prims_. Used for Hypermatter objects
* SewerMode - used to create not only sewers but also all building interiors. _sewertab.cpp_ contains options referencing staircase, building types, storeys, etc. Also used for cables, ladders and fences

No longer used and commented out in the original code:
* ColMode - _ColTab.cpp_, used for collision maps
* MapMode - probably replaced with MapEdMode
