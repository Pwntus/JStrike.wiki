Welcome to the JStrike wiki!

This is an effort to actually document this project.

## Basic client flow

The client is composed of two main components; `Sys` and `processes`.

When the client loads, Sys will start a shell process. The user can then give commands to connect to a game server, show available games and join a game.

### Sys
The Sys component is a class that controls input and runs processes.
When a new process is started it is added to a process stack and any previously running processes will get a `pause()` callback. When a process kills itself, Sys will pop it from the process stack and try to unpause the previous process in the stack by calling `continue()`.
Input is captured by `keypress` `keydown` `keyup` `mousedown` `mouseup` events and sent to the running process.

### Shell
Shell is a process which lets the user type commands. The user can connect to a game server, show available games and join a game. When the user joins a game a new `JStrike` process is started, pausing the Shell process.