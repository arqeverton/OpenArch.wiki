`class:`\
TArchStreamReader

`unit:`\
OpenArchIOFile.pas 

`branch:`\
File

***

The object of this class reads data from an OpenArch File through a data stream.
The read working mechanism works by reading line by line from the data stream, identifying in this line the different data structures that were developed for OpenArch.
Below are some important properties:

| Property | Description |
| --- | --- |
| ArchStream | This property is an Object of the TStream class, which stores the data stream from the openArch file, which is in the path sent when creating the object.  |

The main functions and procedures of this class are:

| function/procedure | Description |
| --- | --- |
| ReadChar | This function read the char in stream and return it. |
| ReadLn | This function reads char by char into a stream storing them until it finds an end-of-line char returning that string. |
| CheckData | This function checks if it is the beginning of a session. |
| EndOfEntity | This function checks if it is the end of an entity. |
| EndOSession | This function checks if it is the end of an session. |
| ReadParameters | This function read parameters in a data structure. |
| GoToSession | Positions the data stream pointer on the indicated session. |
| Read3DPoint | Reads a 3d point-type data structure, and outputs its parameters. |
| ReadStringList | Reads a string list type data structure, returning its parameters. |