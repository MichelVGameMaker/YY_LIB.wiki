**.yy json file specification**
This section is not Game Maker specification but the results from my very limited retro-engineering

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


1.Object .yy file:
___________________

*   properties, overriddenProperties arrays are the most important attributes here.
*   Attribute           Type         Value (= or example)	          Definition/Note
*   resourceType:       {string},    = "GMObject",                     the type that you will find in all Game Maker resources.
*   resourceVersion:    {float},     = "1.0",                          the formating version. 1.0 seems to always work even if I saw some resources with 1.1.
*   name:               {string},    Ex: "oBackground",                the name of the resource as it appears in your Game Maker project.
*   spriteId:           {struct},    {see below},                      a struct with two attributes (name, path) pointing to the sprite resource associated to this object.	
    *   name:         {string},    Ex: "sSPR",                       the name of the sprite resource as it appears in your Game Maker project.
    *   path:         {file path}, Ex: sprites/sSPR/sSPR.yy",        the path to the sprite resource. Path is relative to the Game Maker project directory.
*   solid:              {bool},      Ex: false                         is the object solid, as defined by Game Maker Object Editor. YY does not modify this
*   visible:            {bool},      Ex: false                         is the object visible, as defined by Game Maker Object Editor. YY does not modify this
*   persistent:         {bool},      Ex: true                          is the object persistent, as defined by Game Maker Object Editor. YY does not modify this
*   managed:            {bool},      Ex: false                         I don't know what this is. YY does not modify this.
*   spriteMaskId:       {int?}       Ex: null                          I guess it has to do with collision masj. YY does not modify this.
*   physicsObject:      {bool},      Ex: false                         value of the associated physic attribute, YY does not modify this.
*   physicsSensor:      {bool},      Ex: false                         value of the associated physic attribute, YY does not modify this.
*   !!!!!!!!!!!!!!!!!!!What is below is Work in progress!!!!!!!!!!!!!!!!!!
*   physicsShape: 1, value of the associated physic attribute, YY does not modify this.
*   physicsGroup: 0, value of the associated physic attribute, YY does not modify this.
*   physicsDensity:     {real},       Ex: 0.5                         value of the associated physic attribute, YY does not modify this.
*   physicsRestitution: {real},    Ex: 0.1                            value of the associated physic attribute, YY does not modify this.
*   physicsLinearDamping: {real},  Ex: 0.1                            value of the associated physic attribute, YY does not modify this.
*   physicsAngularDamping: {real}, Ex: 0.1                            value of the associated physic attribute, YY does not modify this.
*   physicsFriction:    {real},      Ex: 0.2                          value of the associated physic attribute, YY does not modify this.
*   physicsStartAwake:  {bool},      Ex: true                         value of the associated physic attribute, YY does not modify this.
*   physicsKinematic:   {bool},      Ex: false                        value of the associated physic attribute, YY does not modify this.
*   physicsShapePoints: {array},                                      value of the associated physic attribute, YY does not modify this.
*   eventList:          {array},                                      list of events defined in Game Maker. Each defined as a struct. YY does not modify this.
*   tags:               {array},                                      I think this is the list of tags defined for the object. YY does not modify this.
*   properties": [],    {array}                                       array of overriden properties (see format below // Property json)
*   overriddenProperties": {array}                                    array of  properties (see format below // Overridden properties json)
*   parent:             {struct},    {see below},                     a struct with two attributes (name, path) pointing to the folder resource (Group from Game MAker IDE)? I do not use this.	
    *   name:         {string},    Ex: "MyGroup",                   the name of the folder resource as it appears in your Game Maker project.
    *   path:         {file path}, Ex: folders/MyGroup/MyGroup.yy", the path to the folder resource. Path is relative to the Game Maker project directory.
 
