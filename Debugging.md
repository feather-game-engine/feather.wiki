Feather currently contains 2 basic debugging functions - Log() and Crash().

## Log
Syntax:

`int Log(const char *message)`

This function takes one argument(text) and prints it to the terminal.

Example:
```
void Begin(){
    Log("Debug Log");
}
```
Output:
```
Debug Log
```
## Crash
Syntax:

`int Crash(const char *message)`

Crash shuts down Feather and provides some extra information while doing this.

Example:
```
void Begin(){
    Crash("Test Crash");
}
```
Output:
```
FATAL ERROR: Test Crash. Engine will now shut down.
```