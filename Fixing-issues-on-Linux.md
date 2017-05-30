### RocketLauncher not found.

This is due to RocketLauncher.exe not being in the "unturned" folder.


### No permission when launching ./start.sh or ./update.sh

You will need to give yourself permissions through the terminal

> chmod 755 update.sh

> chmod 755 start.sh


## Common issues

Symptoms:
	My server crashes frequently or not so frequently during startup, runtime or shutdown. 
	The console becomes unresponsive and output freezes completely but it does forward console input to the server instance. 
	After being unresponsive for an unknown time period the server finally crashes with a SIGSEGV exception.
Solution: 
	Downgrade from Mono v4.x.x to Mono v3.12.1
System:
	Ubuntu 16.04, 64-bit