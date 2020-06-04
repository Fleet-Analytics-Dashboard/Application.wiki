_These are instructions to follow for building, running, and deploying our application as well solving frequently occuring problems. Will be later fixed._

# Building, Running, and Deploying
_Will be added later_
## Building
## Running
## Deploying

# Frequent development problems
**Changing branches may lead to address already in use issue**
After changing a branch, a local Python application does not terminate the previous application. Therefore, it must be terminated (OSError: [Errno 48] Address already in use).**

1. Open a terminal
2. ps -fA | grep python (lists all running Python applications with its respective number)
3. kill <numberOfRunningApplication> (kills the respective application)
4. Now the app can again run on the local standard port (it was freed up) 