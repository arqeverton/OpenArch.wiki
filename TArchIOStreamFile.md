`class:`\
TArchIOStreamFile

`unit:`\
OpenArchIOFile.pas 

`branch:`\
File

***
This class implements the IArchIOFile interface, whose functionality is to read and write .oap and oatp files (OpenArch project file and OpenArch template file).
It is aggregated in the [TArchProject](https://github.com/arqeverton/OpenArch/wiki/TArchProject) class, passing on to it the information read from the file, and writing the information sent by the aggregator class to the file.

The main private variables and properties of this class are:

| Property | Description |
| -------  | -------     |
| Reader | This property receives an Object of the [TArchStreamReader](https://github.com/arqeverton/OpenArch/wiki/TArchStreamReader) class, which operationalizes the functions of reading files. |
| Writer | This property receives an Object of the TArcStreamWriter class, which operationalizes the file writing functions. |
| FHeader | This variable receives an Object of the [TArchFileHeader](https://github.com/arqeverton/OpenArch/wiki/TArchFileHeader) class, which loads the basic information from the OpenArch file. |

The main functions and procedures of this class are:

| function/procedure |  Description |
| --- | --- |
| SaveData | This procedure saves the project data, writing the information that is passed by parameter. |
| LoadData | This function load data from the file, and return this information in parameters to the project. |
| LoadHeader | Procedure called from within the LoadData function, responsible for fetching the Header's information from the File. |
| LoadSection | This function loads information from a specific section of the Archive. |