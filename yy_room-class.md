## Arguments
yy_room constructor requires two arguments: 
* the Game Maker project **directory** where the room is stored (string)
* and the **name** of the room (string).

## Return
yy_room constructor returns a struct that has two important private variables: 
* one storing the **data** from Game Maker .yy file
* one storing the **path** to the Game Maker project directory.

## Methods
It also comes with the following methods:
### Data Management from / to .yy file:
*   .set_from_file(gm_project_directory, room_name):                            Parse the Game Maker room .yy file targeted by the specified path and room name, and store its data in the __struct variable.
*   .save_to_directory():							                              Save the data from the __struct variable to the associated Game Maker room .yy file, with proper formating.
*   .get_project_directory():						                              Return the Game Maker directory defined for this yy_room, the one that will be used to save back data to the .yy file.
*   .is_set():									                              Return true if this yy_struct has set its data... sort of.
### Creating layers:
*   .instance_layer_create(name, depth, grid_x, gridy):                         Create a layer for instances.
*   .asset_layer_create(name, depth, grid_x, gridy):                            Create a layer for assets.
*   .background_layer_create(name, depth, grid_x, gridy, coulour):              Create a layer for background.
*   .tile_layer_layer_create(name, depth, grid_x, gridy, tileset):              Create a layer for tilemaps with no tile data. You also need to call layer_tiles_data_set() on this layer, to set its tile data. 
### Creating instances and sprites:
*   .instance_create(x, y, layer_struct, object_name, variables_struct, register): Create an instance on the targeted layer. You need to pass it the full layer_struct returned by instance_layer_create(), not the layer's name as a string. Please note that instance_create() method returns the struct describing the instance placed in the room and not the name (identifier) of the instance. 
If you need to store the reference of this instance, you can use its .name value (the INST_A2B8 that you see in the room editor).
*   .instance_set_property(instance_struct, property_name, property_value):        Set a property (i.e. variable from variable definition) into an instance. The variable needs to be defined in the object: you can do it before or after calling this, but your room will not take properties into account if they do not exist in object files.
*   .register_instance_creation                                                 Work in progress.
*   .remove_instance_creation                                                   Work in progress.
*   .asset_create()                                                             Work in progress.
### Getters and setters for the room data:
*   .get_width():                                                               Return room width.
*   .set_width(width):                                                          Set room witdh.
*   .get_height():                                                              Return room height.
*   .set_height(height):                                                        Set room height.
*   .get_name():                                                                Return the name of the room.
*   .get_instance_creation_order():                                             Return the array with instances creation order.
*   .set_instance_creation_order(_inst_creation_order_array):                   Set the instances creation order.
*   .clear_instance_creation_order():                                           Clear the instances creation order.
*   .get_layers():                                                              Return the array with all layers.
*   .set_layers(_layers_array):                                                 Set the array with all layers.
*   .clear_layers():                                                            Clear the array with all layers.
*   .add_layer(_layer_struct, overridde):                                       Add a layer to the room.
*   .get_layer(_layer_name):                                                    Return the layer_struct associated to the layer name.
### Getters and setters for a layer_struct:
*   .layer_visible_get(layer_struct):                                           Return the layer's visible flag.
*   .layer_visible_set(layer_struct, visible):                                  Set the layer's visible flag.
*   .layer_grid_x_set(layer_struct, grid_x):	                                Set the layer's grid width/cell width.
*   .layer_grid_y_set(layer_struct, grid_y):	                                Set the layer's grid height/cell height.
*   .layer_depth_get(layer_struct):                                             Return the layer's depth.
*   .layer_depth_set(layer_struct, depth):				        Set the layer depth.
*   .layer_instances_get(layer_struct):                                         Return the layer's instances array.
*   .layer_instances_set(layer_struct, instances):                              Set the layer's instances array.
*   .layer_instances_clear(layer_struct):                                       Clear the layer's instances array and remove those instances from the instance creation order.
*   .layer_tiles_data_set(layer_struct, tiles_width, tiles_height, tiles_data): Define the layer's data, using serialized format.
*   .layer_tileset_set(layer_struct, tilset_name):                              Define the layer's tile set.
### Getters and setters for a sprite_struct	:
*   .asset_image_xscale_set(asset_struct, scale):	                        Set the asset's x scale.
*   .asset_image_yscale_set(asset_struct, scale):	                        Set the asset's y scale.
*   .asset_image_blend_set(asset_struct, blend):	                        Set the asset's x image_blend.
*   .asset_image_angle_set(asset_struct, angle):	                        Set the asset's x image_angle.
*   .asset_image_speed_set(asset_struct, speed):	                        Set the asset's image_speed.
*   .asset_image_x_set(asset_struct, x):                                        Set the asset's x coordinate.
*   .asset_image_y_set(asset_struct, y):                                        Set the asset's y coordinate.