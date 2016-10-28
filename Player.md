Player class controlling movement and states.

[Properties](#properties)

[Methods](#methods)

## Constructor
**Player ()**

The constructor takes no arguments.

## Properties
`.graphicsHandler` - Reference to a GraphicsHandler object.

`.controls` - THREE.PointerLockControls object.

`.velocity` - THREE.Vector3 object.

`.height` - Integer player height.

`.weight` - Integer player weight.

`.speed` - Integer player speed.

`.friction` - Factor to reduce player movement.

`.jumpVelocity` - Integer velocity force.

`.airBorne` - Boolean airborne status.

`.moving` - Boolean moving status.

`.aiming` - Boolean aiming status.

`.shooting` - Boolean shooting status.

`.rayspace` - Integer length before raycaster should stop a collision.

`.focus` - Boolean pointerlock status.

`.delta` - Current frame delta time.

`.keys` - Object containing key status.

## Methods

**.init ( `object` graphicsHandler )**

Set the GraphicsHandler reference.

**.setControls ( `boolean` state )**

Enable / disable the .controls property.

**.setPosition ( `object` pos )**

Set the .controls property position (move player camera).

**.getPosition ()**

Return the .controls property position object.

**.getDirection ()**

Return a normalized THREE.Vector3 direction vector of the .controls property.

**setKey ( `int` key, `boolean` direction )**

Update the .keys property and appropriate state properties.
Call .graphicsHandler.zoom() with the .aiming state.

