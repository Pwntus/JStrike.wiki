Class handling input and processes.

[Properties](#properties)

[Methods](#methods)

## Constructor
**Sys ()**

The constructor takes no arguments.

## Properties
`.stack` - Process stack.

## Methods

**.inputHandler ( `object` event )**

Call input() event on current running process.

**.interruptHandler ( `object` event )**

Callback method when a process makes an interrupt.

**.startProcess ( `object` process )**

Pause any running processes in the stack and add the new process.

**.killMe ()**

Kill and remove current running process.
