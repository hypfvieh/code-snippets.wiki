# spinningwheel.sh
Everybody knows them, but most of the time they are used by perl or python scripts.
I talk about the spinning wheels in a shell.

This is a simple bash implementation of a spinning wheel. You can convert this code to a function which you export to a extra script and call it. If your process is done, you can stop the spinner by sending SIGTERM, SIGINT or SIGKILL to it.
