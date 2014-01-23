General
----------------------------
Use meaningful names.
Don't use abbreviations.

File names
--------------------------------
Only lower case, underscores only if really necessary.

A file should be called like the biggest class / function it contains.

Classes
----------------------------------
CamelCase, no prefix or underscores.

First letter must be in upper case.

Should be called like the file it is in.

Function names
----------------------------
CamelCase, no underscores.

First letter must be in lower case.

Function parameters
----------------------------
All but pointers and primitive types have to be passed as const reference.

getter/setter
----------------------------
No "get"-prefix for getter functions, they must be called like the variable it gets.

A getter must be const.

"set"-prefix for setter functions, must only contain one parameter. Must be named like the variable it sets.

Set functions have to compare the new value with the old value, only if they differ the new is set.

Member variables
----------------------------
pass

Global variables
----------------------------
Do not use!

Local variables
----------------------------
