yy_sprite constructor requires two arguments: the Game Maker project directory where the sprite is stored and the name of the sprite.
The resulting struct has two private variables: one storing the data from Game Maker .yy file and one storing the path to the Game Maker project directory.
It also comes with the following methods:
## Data Management from / to .yy file:
*   .set_from_file(gm_project_directory, sprite_name): Parse the Game Maker sprite .yy file targeted by the specified path and sprite name, and store its data in the __struct variable.
*   .save_to_directory():                              Save the data from the __struct variable to the associated Game Maker sprite .yy file, with proper formating.
*   .get_project_directory():                          Return the Game Maker directory defined for this yy_sprite, the one that will be used to save back data to the .yy file.
*   .is_set():                                         Return true if this yy_struct has set its data... sort of.
## Getters for the sprite data:
*   .get_name():    Return the name of the sprite.
*   .get_width():   Return the width of the sprite.
*   .get_height():  Return the height of the sprite.
*   .get_xorigin(): Return the x coordinate of the origin of the sprite.
*   .get_yorigin(): Return the y coordinate of the origin of the sprite.