This section is NOT Game Maker specification but the results from my very limited retro-engineering
## Romm .yy file / json
The room file is a BIG json. For YY library, the most important part of this json is the layers array.

  |Attribute                  |Type         | Value (= or example)	         | Definition/Note
  |---                        |---          | ---                            | ---
  |resourceType:              |{string},    = "GMObject",                    |the type that you will find in all Game Maker resources.
  |resourceVersion:           |{float},     = "1.0",                         |the formating version. 1.0 seems to always work even if I saw some resources with 1.1.
  |name:                      |{string},    Ex: "ROOM1",                     |the name of the resource as it appears in your Game Maker project.
  |isDnd:                     |             |false,                          |
  |volume:                    |             |1.0,                            |
  |parentRoom:                |             |null,                           |
  |views:                     |{array}      |                                |array holding the 8 views, , YY does not modify views that will be inherited from the parsed file
  |layers:                    |{array}      |                                |this the heart of a room content. Each layer is a struct has defined below in the layer section
  |inheritLayers:             |false,       |,                               |
  |creationCodeFile:          |"",          |,                               |
  |inheritCode":              |{}           |false,                          |
  |instanceCreationOrder      |{array},     |{see below},                    |lists all the instances in the room in the order that they will be created.  (each instances is a struct with two attribute : the instance ID and the path to the room)
  |  >name:                   |{string},    |                                |the name of the instance (ex: inst_442BED1)
  |  >path:                   |{path},      |                                |rooms/ROOM1/ROOM1.yy
  |inheritCreationOrder:      |{}           |false,		                     |
  |sequenceId:                |{}           |null,		                     |
  |roomSettings:              |{struct}     |{see below},                    |struct with the four  room settings: inherit settings, width, height, persistent. YY does not modify those
  |  >inheritRoomSettings:    |{bool},      |false,                          | I will document later.
  |  >Width:                  |{int},       |1280,                           |width for the room, 
  |  >Height:                 |{int},       |1280,                           |height for the room,
  |  >persistent:             |{bool}       |false,                          |I will document later.
  |viewSettings:              |{struct}     |{see below},                    |struct with the four view settings: inherit settings, enable, clear background, clear display buffer. YY does not modify those
  |  >inheritViewSettings:    |{bool},      |false,                          |enable the inheritance of this Views settings independently of the rest of the room settings.
  |  >enableViews:            |{bool},      |false,                          |enable camera views in the room.
  |  >clearViewBackground:    |{bool},      |false,	                         |I will document later.
  |  >clearDisplayBuffer:     |{bool},      |true,                           |enable pre-filling of the display buffer before drawing anything else.
  |physicsSettings:           |{struct}     |{see below},                    |struct with the five physics settings: inherit settings, physics, GravityX, GravityY, PixToMetres
  |  >inheritPhysicsSettings: |{bool},      |false,                          |enable the inheritance of this Physics settings independently of the rest of the room settings.
  |  >PhysicsWorld:           |{bool},      |false,                          |enable Physics for the room.
  |  >PhysicsWorldGravityX:   |{real},      |0.0,                            |the x component of the gravity vector for the room.
  |  >PhysicsWorldGravityY:   |{real},      |10.0,                           |the y component of the gravity vector for the room.
  |  >PhysicsWorldPixToMetres:|{real},      |0.1,                            |the ratio of pixels on screen to metres in the real world for the room. A ratio of 32:1 will be specified as 1/32 (or 0.03125)
  |parent:                    |{struct},    |{see below},                    |a struct with two attributes (name, path) pointing to the folder resource (Group from Game MAker IDE)? I do not use this.	
  |  >name:                   |{string},    |Ex: "MyGroup",                  |name of the folder resource as it appears in your Game Maker project.
  |  >path:                   |{file path}, |Ex: folders/MyGroup/MyGroup.yy",|path to the folder resource. Path is relative to the Game Maker project directory.
  |tags:                      |{array},     |Ex: []                          |I think this is the list of tags defined for the object. YY does not modify this.


## Layer json
I haven't documented the layer's json.  
A layer json is stored within the layers array of the room json.  
Layer json have variations depending on their type.  
The most important part of the layer json is the instances array for instance layer, the tiles array fot the tile layer, the assets array for assets layer. Those arrays hold the data for all assets populating the layer


## Instance json
I haven't documented the instance's json.  
An instance json is stored within the instances array of the layer json.  
A key part of the instance json deals with property stored in both Properties array (using [Property json format](#prop)) and the OverriddenProperties array (using [Overriden Property json format](#over)).

## Tiles data
Tiles data is stored within the Tiles array of the room json.  
YY uses the serialized format for tiles data. This is just the list of all tiles data one after another (considering tile index and mirroring).  
Game Maker 2.3 introduced a new format which is the compressed format which is more complex to encode. Game Maker will automaticaly translates tiles data frop the serialized format to the compressed format so that we can just lazily parse data using the serialized formating.  
Please note that if you change a tile layer in a project currently opened in Game Mzker IDE, you will need to close and reopen the room for your changes to be reflected in the room editor.


## Object .yy file / json
properties array and overriddenProperties arrays are the most important attributes for YY library.

  |Attribute             |Type         |Value (= or example)	        |Definition/Note
  |---                   |---          |---                             |---
  |resourceType:         |{string},    |= "GMObject",                   |the type that you will find in all Game Maker resources.
  |resourceVersion:      |{float},     |= "1.0",                        |the formating version. 1.0 seems to always work even if I saw some resources with 1.1.
  |name:                 |{string},    |Ex: "oBackground",              |the name of the resource as it appears in your Game Maker project.
  |spriteId:             |{struct},    |{see below},                    |a struct with two attributes (name, path) pointing to the sprite resource associated to this object.	
  |  >name:              |{string},    |Ex: "sSPR",                     |the name of the sprite resource as it appears in your Game Maker project.
  |  >path:              |{file path}, |Ex: sprites/sSPR/sSPR.yy",      |the path to the sprite resource. Path is relative to the Game Maker project directory.
  |solid:                |{bool},      |Ex: false                       |is the object solid, as defined by Game Maker Object Editor. YY does not modify this
  |visible:              |{bool},      |Ex: false                       |is the object visible, as defined by Game Maker Object Editor. YY does not modify this
  |persistent:           |{bool},      |Ex: true                        |is the object persistent, as defined by Game Maker Object Editor. YY does not modify this
  |managed:              |{bool},      |Ex: false                       |I don't know what this is. YY does not modify this.
  |spriteMaskId:         |{int?}       |Ex: null                        |I guess it has to do with collision masj. YY does not modify this.
  |physicsObject:        |{bool},      |Ex: false                       |value of the associated physic attribute, YY does not modify this.
  |physicsSensor:        |{bool},      |Ex: false                       |value of the associated physic attribute, YY does not modify this.
  |physicsShape:         |{int?},      |Ex: 1                           |value of the associated physic attribute, YY does not modify this.
  |physicsGroup:         |{int?},      |Ex: 0                           |value of the associated physic attribute, YY does not modify this.
  |physicsDensity:       |{real},      |Ex: 0.5                         |value of the associated physic attribute, YY does not modify this.
  |physicsRestitution:   |{real},      |Ex: 0.1                         |value of the associated physic attribute, YY does not modify this.
  |physicsLinearDamping: |{real},      |Ex: 0.1                         |value of the associated physic attribute, YY does not modify this.
  |physicsAngularDamping:|{real},      |Ex: 0.1                         |value of the associated physic attribute, YY does not modify this.
  |physicsFriction:      |{real},      |Ex: 0.2                         |value of the associated physic attribute, YY does not modify this.
  |physicsStartAwake:    |{bool},      |Ex: true                        |value of the associated physic attribute, YY does not modify this.
  |physicsKinematic:     |{bool},      |Ex: false                       |value of the associated physic attribute, YY does not modify this.
  |physicsShapePoints:   |{array},     |Ex: []                          |value of the associated physic attribute, YY does not modify this.
  |eventList:            |{array},     |Ex: []                          |list of events defined in Game Maker. Each defined as a struct. YY does not modify this.
  |properties:           |{array}      |Ex: []                          |array of overriden properties (see format below // Property json)
  |overriddenProperties: |{array}      |Ex: []                          |array of  properties (see format below // Overridden properties json)
  |parent:               |{struct},    |{see below},                    |a struct with two attributes (name, path) pointing to the folder resource (Group from Game MAker IDE)? I do not use this.	
  |  >name:              |{string},    |Ex: "MyGroup",                  |name of the folder resource as it appears in your Game Maker project.
  |  >path:              |{file path}, |Ex: folders/MyGroup/MyGroup.yy",|path to the folder resource. Path is relative to the Game Maker project directory.
  |tags:                 |{array},     |Ex: []                          |I think this is the list of tags defined for the object. YY does not modify this.

## <a name="prop">Property json</a>
A property is a variable from the [Variables Definitions] section of the Object Editor. 
Property json appear in object files and within instances data in room files.
Properties need to use the proper category in object files (Property or overriddenProperty) and to reference the proper object (where it is defined)
'classic' Properties are those just defined in the current object and not in its parents/ancestors. They appear in the object file using the Property type and reference the current object.

The struct is mainly flat with two nested structs
  |Attribute             |Type         | Value (= or example)	        | Definition/Note
  |---                   |---          | ---                            | ---
  |name                  |             |                                | name of the property
  |value                 |             |                                | default value of the property
  |type                  |{int}        |                                | value defining the type o variable
  |rangeMin		 |             |                                | 
  |rangeMax		 |	       |                                | 
  |rangeEnabled          |{bool},      |                                | 
  |propertyId		 |	       |                                | 
  |objectId		 |	       |                                | 

## <a name="over">Overriden Property json</a>
A property is a variable from the [Variables Definitions] section of the Object Editor.   
Property json appear in object files and within instances data in room files.  
Properties need to use the proper category in object files (Property or overriddenProperty) and to reference the proper object (where it is defined). 
Overridden properties are those inherited from parents/ancestors but modified for the current object. They appear in the object file using the overriddenProperty type and reference the ??? and in instance.
  The struct is mainly flat with two nested structs
  |Attribute             |Type         | Value (= or example)	        | Definition/Note
  |---                   |---          | ---                            | ---
  name 			         |			   | empty (name is ins propertyId) | 
  value			         |			   |                                | 
  propertyId			 |			   |                                | 
  objectId			     |			   |                                | 

Please note, fully inherited properties (= those not modified in the object and are fully inherited from parents/ancestors) do not appear in the object file. When defined in an instance they reference the exact parent where they come from.
