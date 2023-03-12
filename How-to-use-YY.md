## How to use

### Overall process
YY is not capable of creating files (to avoid having too much impact in your project structure), you will need to recycle existing files already created within Game Maker. 
The typical process runs in three steps: 
-	1.create a yy_class from an existing Game Maker file, this will hold all data from the targeted Game Maker file, 
-	2.update the data accordingly to your need, 
-	3.write back the data to the file.

Example:<br>
> // 1.create a yy_room for the current room<br>
> var _room = new yy_room(filename_dir(GM_project_filename), room_get_name(room)); <br>
> // 2.update the data<br>
> _room.set_width(400); // change room size<br>
> _room.instance_layer_create("layer_1", 100) // create a layer in the room at depth 100<br>
> var _inst _room.instance_create(0, 0, _room.get_layer("layer_1"), "YY_TEST_object3") // create an instance onto the layer<br>
> _room.instance_set_property(_inst, "health", 10) // set a property for the instance (=variables value from the [Variable] section for the instance in the Room Editor).<br>
// 3.write back the data to the file<br>
_room_struct.save_to_directory();<br>

### Effects within Game Maker IDE
Once a Game Maker .yy file updated with save_to_directory(), changes will be reflected within Game Maker IDE. Updating a project which is currently opened is fine. Indeed, Game Maker IDE is smart enough to detect these changes 'live' and ask you what to do in a warning window. If you click 'Save', YY changes will be deleted and the resource will be kept unchanged, if you click 'Reload', YY changes will be taken into account.  

Please note that, some updates are not imediately visible in Game Maker IDE, notably:
- when modifying object variables from the [Variables Definitions] section of the Object Editor, you will need to close the section and reopen it.
- when modifying tiles for a tile layer, you will need to close the associated room and reopen it.

### Classes and functions documentation
[See the wiki for more details](https://github.com/MichelVGameMaker/YY_LIB/wiki) 
Documentation is a limited so far.
