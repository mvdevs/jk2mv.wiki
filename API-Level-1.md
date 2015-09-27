# Overview
[Header File](https://github.com/mvdevs/jk2mv/blob/d1cb7a6c2a233f8f5f3b10578d9e8f2e1706cad3/src/api/mvapi.h)  
Minimum required JK2MV version: 1.1

# Syscalls
**MVAPI_CONTROL_FIXES**  
Definition: qboolean trap_MVAPI_ControlFixes(mvfix_t fixes);  
Syscall Number: 703 (asm: -704)  

Turns exploit fixes in the engine on and off. This can be used to implement better fixes then what is possible from on the engines scope. _fixes_ is a bitvalue field which is expected to be a list of OR conjugated mvfix_t entrys. Every call to this function overwrites previous calls.

Example:
```C
if ( trap_MVAPI_ControlFixes(MVFIX_GALAKING | MVFIX_BROKENMODEL) ) {
	G_Printf("Could not control JK2MV fixes.\n");
}
```
This example code switches the engine fixes for galaking and broken models off.  
  
**MVAPI_GET_VERSION**  
Definition: mvversion_t trap_MVAPI_GetVersion(void);  
Syscall Number: 704 (asm: -705)  

Get the currently running gameversion from the engine. This is only useful if your mod is based on the mvsdk.