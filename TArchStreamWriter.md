`class:`\
TArchStreamWriter

`unit:`\
OpenArchIOFile.pas 

`branch:`\
File

***
The Object of this class writes data to an OpenArch file. Like the reading mechanism of the [TArchStreamReader](https://github.com/arqeverton/OpenArch/wiki/TArchStreamReader) class, it also uses methods for writing to a loaded TStream.

Below are some important properties:
| Property | Description |
| --- | --- |
| ArchStream | This property is an Object of the TStream class, which stores the data stream from the openArch file, which is in the path sent when creating the object.  |

The main functions and procedures of this class are:

| function/procedure | Description |
| --- | --- |
| WriteParam | This procedure writes a line to the file, composed of a parameter and an intrinsic value, according to the structure of the OpenArch file. 
| Write3DPoint | Write a special type of parameter to the file, which is a 3d point. |
| WriteSection | Writes the start of a data session to the Archive. |
| WriteObject | Write the beginning of an object to the File. |
| WriteEndObject | Write the end of an object to the file. |

