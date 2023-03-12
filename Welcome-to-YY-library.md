# YY LIB - Game Maker Files Modifier
YY is a small collection of functions to adjust Game Maker room files and object files within your project directory. It is intended to pair with external level editor to facilitate import into Game Maker project.

## About L2G

### Use case
YY allows to modify Game Maker room files and object files. It is intended to help people work on level editor features. For example to import room data from an external level editor or to replicate in room data modifications done at runtime. 

### Features
It allows to modify rooms, in particular by creating layers and populating them with instances or tiles.  
It also allows to modify object, in particular by creating properties (=variables from [Variables Definitions] section of Objects Editor).  
I tried to keep the syntax close to what you would use in GML so that you can, for example, create an instance in your room file with instance_create().  
There is a basic demo with two example of how to parse a room at runtime in room .yy file. The first showcases serializing instances created at runtime. The second showcases serializing tiles that you have created at runtime.  
I have another example allowing to import the full configuration for entities from a LDtk file, but it is not documented.

### License
YY is fully free. Do whatever you want with it.

### Version and Platform
YY is tested on Game Maker LTS and on windows platform.

### Features overview
Layer :
- create layers (instances layer, assets layer, tiles layer and background layer).
- modify layers' attribute (depth, visible, grid).
- populating layers with instances, tiles and sprites depending on their type.
- clear all layers or clear a specific layer. 

Instances : 
- setting instances' attributes (x/y position, scales, image_angle, image_speed, image_blend)
- setting properties values for instances (=variables value from the [Variable] section for the instance in the Room Editor). 

Object:
- modify objects configuration, in particular properties (=variables from [Variables Definitions] section of Objects Editor).

### YY respects Game Maker formating
YY manages data accordingly to what Game Maker expects. In particular:
- creating an instance into a room will also add it to the instances_creation_order.
- deleting an instance will also delete it from the instances_creation_order.
- creating a property into an object will set the proper type and the proper object (potentialy a parent/ancestor).
- setting a property value into an instance will make sure the property exists and points to the proper object (looping in parent/ancestor).

## Behind the hood

YY mainly relies on Juju's SNAP to preserve the json format expected by Game Maker. SNAP offers advanced data parsing features. If you do not know about it, or worse about Juju’s library, you can check them out here: https://github.com/JujuAdams.  
Other than that, YY is just there to modify data structure accordingly to what Game Maker expects. For instance, it will scan object's ancestors for property definition to avoid conflict, it will delete instances from the 'creation order' list when deleting instances from a layer.... It does a lot of data processes and is not fast.
