# AssetHandler
Class to load various assets.

[Properties](#properties)

[Methods](#methods)

## Constructor
**AssetHandler()**

The constructor takes no arguments.

## Properties
**.jobs**

Array holding job objects.

**.jobStatus**

Array holding percentage loaded for each job.

**.waitGroup**

Integer equivalent to the jobs array length.

**.weapons**

Object containing a key-object pair of loaded weapons.

**.graphicsHandler**
Reference to a GraphicsHandler object.

## Methods

**.init ( graphicsHandler )**

`graphicsHandler` object

Set the GraphicsHandler reference.

**.addJob ( job )**

`job` object

Prepend a job object to the .jobs property.

**.getWeapon ( weapon )**

`weapon` string

Return the weapon object from the .weapons property.

**.jobsLoaded ()**

Return boolean if all jobs in the .jobs property loaded.

**.load ()**

Load objects in the .jobs property.

**loadUI ()**

Update the UI with the total load progress.

