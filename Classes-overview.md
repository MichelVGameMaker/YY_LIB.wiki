YY offers three classes; one for room, one for object and one 'light' for sprite:<br>
* [yy_room](https://github.com/MichelVGameMaker/YY_LIB/wiki/yy_room-class) The room class allows to create and modify layers, and to create and modify instances (including their properties).<br>
* [yy_object](https://github.com/MichelVGameMaker/YY_LIB/wiki/yy_object-class) 	The object class allows to create properties (=variables from [Variables Definitions] section of Objects Editor).<br>
* [yy_sprite](https://github.com/MichelVGameMaker/YY_LIB/wiki/yy_sprite-class) 	The sprite class only allows to get sprite dimensions, and not to modify the file itself yet. Work in progress.<br>

Each constructor requires the Game Maker project directory and the asset name.<br>
It returns a struct (with the asset's formated in a json) and methods to get and set key attributes.<br>

_NB: I decided not to create classes for the instances and the layers created by YY to keep the yy_room struct clean from methods. So structs returned by instance_create(), asset_create() or any layer_XX_create() will have no method. To modify instances, assets and layers please use the methodes from the yy_room class. For instance .layer_visible_get() takes one argument which is the struct return by layer_XX_create() (not the layer name as a string).<br>_