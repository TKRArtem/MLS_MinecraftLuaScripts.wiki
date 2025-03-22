Your scripts are located in the `luascripts` folder within your game directory.

The Minecraft command used to manage your scripts is: `/script`
#### `/script` Command Usage:
 - `/script run <filepath> <threadName>` — Executes the specified script, where <filepath> is the relative path to your script file (with the "luascripts" folder as the root), and <threadName> is the name used to reference the script's running thread.
 - `/script stop <threadName>` — Stops the specified thread, where <threadName> is the name of the running thread you want to stop.
 - `/script stop all` — Stops all running threads.
 - `/script list` — Lists all active threads.