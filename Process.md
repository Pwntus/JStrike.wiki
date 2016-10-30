Class extended by process classes.

[Properties](#properties)

[Methods](#methods)

## Constructor
**Process ()**

The constructor takes no arguments.

## Properties
`.running` - boolean running state.

## Methods

**.pause ()**

Set the .running property to false.

**.continue ()**

Set the .running property to true.

**.isRunning ()**

Return the .running property value.

**.interrupt ( `object` event )**

Call .interruptHandler of the Sys object.
