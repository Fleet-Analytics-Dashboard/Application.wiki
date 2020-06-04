_These are instructions to follow for building, running, and deploying our application as well solving frequently occuring problems. Will be later fixed._

# Building, Running, and Deploying
_Will be added later_
## Building
## Running
## Deploying

# Frequent development problems
**Rerunning a local Python application does not terminate the previous application**

_OSError: [Errno 48] Address already in use_

1. Open a terminal
2. ps -fA | grep python (lists all running Python applications with its respective number)
3. kill <numberOfRunningApplication> (kills the respective application)
4. Now the app can again run on the local standard port (it was freed up) 