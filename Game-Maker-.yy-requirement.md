YY manages data accordingly to what Game Maker expects. In particular:
- adding an instance to the instances_creation_order when creating it into a room.
- referencing the proper type and object when defining a property into an object.
- referencing the proper object when setting a property value into an instance and making sure the property exists before doing so.

### Properties
A property is a variable from the [Variables Definitions] section of the Object Editor.
Properties need to use the proper category in object files (Property or overriddenProperty) and to reference the proper object (where it is defined), in object files and for instances data in room files.
The rules are as follow:
- Classic Properties are those just defined in the current object and not in its parents/ancestors. They appear in the object file using the Property type and reference the current object.
- Inherited properties are those not modified in the object and are fully inherited from parents/ancestors. They do not appear in the object file. When defined in an instance they reference the exact parent where they come from.
- Overridden properties are those inherited from parents/ancestors but modified for the current object. They appear in the object file using the overriddenProperty type and reference the ??? and in insyance.

YY uses the serialized format for tiles data. This is just the list of all tiles data one after another (considering tile index and mirroring). Game Maker 2.3 introduced a new format which is the compressed format which is more complex to encode. Game Maker will automaticaly translates tiles data frop the serialized format to the compressed format so that we can just lazily parse data using the serialized formating. Please note that if you change a tile layer in a project cureently opened in Game Mzker IDE, you will need to close and reopen the room for your changes to be reflected in the room editor.
