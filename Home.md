Design thoughts:

Init passes the number of gamepads you want to use.  The driver will look through each evdev device, and try and match it's name with a "supported" string.  On success, it'll add it to an internal list of gamepads.

To use, we want a blocking and non-blocking read call.
Each takes a parameter of which gamepad we want to use...for example, if we init with 3 gamepads, you can call gamepad.read_block(1) to read the 2nd gamepad (uses C-style indexing).  That will then use the list to find the second (or index 1 in this case) gamepad.

Probably want a default read_noblock and read_block function that only look at the first gamepad.
Also probably want a default "read" that does one of the reads...not sure which one is better for default.