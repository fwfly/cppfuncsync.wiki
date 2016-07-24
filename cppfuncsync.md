# Welcome to the cppfuncsync project.
cppfuncsync is a simple tool to sync your .h and .cpp file.

it didn't handle complex cpp structure and files, but it still works in simple structure.

To do:

1. Configure file Mechanism:
   Read configure file to handle serious of cpp and h file sync.
2. multiple class in a file: 
   Basically, I assume there is one class in one file.
   If there are multiple classes in file, it will miss class or function
3. Build cpp struct.: 
   For now, this method use index of { and ; to distinguish if this is a function scope or class scope.
   However, this may got some errors if { is not in first position or ; is not in the same line.
4. Error handling
5. testing testing testing
