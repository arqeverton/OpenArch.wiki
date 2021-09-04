`class:`\
TArchFileHeader

`unit:`\
OpenArchIOFile.pas 

`branch:`\
File

***

The object of this class stores File Header information. The Header loads data such as: Author, File Creation Date, File Name, OpenArch Version and so on.

The main private variables and properties of this class are:

|  Property | Description |
| --- | --- |
| FileName | The File's name. |
| Author | The Name of the Author |
| CreationDate | The Creation's date of the file. |
| ModificationDate | The Modifications'a date of the File |
| CreationSystem | Specify the operational system that file was created. |
| LastModificationSystem | Specify the last operational system that file was modified. |
| OpenArchVersion | Indicates the version of the OpenArch.  |

The main functions and procedures of this class are:

| function/procedure | Description |
| --- | --- |
| LoadHeader | Load the Header's information from the File. |