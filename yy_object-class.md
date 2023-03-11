## Arguments
yy_room constructor requires two arguments: 
* the Game Maker project **directory** where the object is stored (string)
* and the **name** of the object (string).

## Return
yy_room constructor returns a struct that has two important private variables: 
* one storing the **data** from Game Maker .yy file
* one storing the **path** to the Game Maker project directory.

## Methods
It also comes with the following methods:
### Data Management from / to .yy file:
*   .set_from_file(gm_project_directory, object_name): Parse the Game Maker object .yy file targeted by the specified path and object name, and store its data in the __struct variable.
*   .save_to_directory():                              Save the data from the __struct variable to the associated Game Maker object .yy file, with proper formating.
*   .get_project_directory():                          Return the Game Maker directory defined for this yy_object, the one that will be used to save back data to the .yy file.
*   .is_set():                                         Return true if this yy_struct has set its data... sort of.
### Getters and setters for name and parent:
*   .get_name():			                             Return the name of the object.
*   .get_parent_name():	                             Return the name of the parent object or undefined.
*   .get_parent_struct():	                             Return object_struct with all file data of the parent object or undefined.
### Getters and setters for the properties array:
*   .get_properties():                                 Return the array of 'Classic' Properties with all their data.
*   .set_properties(properties_array):                 Set the array of 'Classic' Properties.
*   .clear_properties():                               Clear the array of 'Classic' Properties.
*   .get_overridden_properties():                      Return the array of 'Overriden' Properties with all their data.
*   .set_overridden_properties(properties_array):      Set the array of 'Overriden' Properties. 
*   .clear_overridden_properties():                    Clear the array of 'Overriden' Properties.
### Getters and setters for property:
*   .add_property(property_struct, overridde, respect_ownership): Add the property definition to the object, after evaluating if the property is inherited from a parent object.
*   .get_property_owner()  
*   .get_property(): 
*   .exists_property
*   .exists_property:		                             Return true if a property with the associated name exists in this object (or its ancestors).
*   .property_is_overriden
*    ... Work in progress