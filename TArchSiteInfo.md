`class:`\
TArchSiteInfo

`unit:`\
[OpenArchProjectInfo.pas](https://github.com/arqeverton/OpenArch/blob/main/Source/Project/OpenArchProjectInfo.pas)

`folder:`\
[Project](https://github.com/arqeverton/OpenArch/wiki/Project)

***
This class stores project site information, it is inserted in an object of [TArchProject](https://github.com/arqeverton/OpenArch/wiki/TArchProject) class.

Main properties and variables:

| Property | Description  |
| ---      |:---         |
| SiteName | A Name for the site |
| SiteDescription | The Site description |
| SiteID | Site Identificator |
| SiteFullAddress | The full addres of the Site |
| SiteArea | The Área of the site ( in squarted meter normally), although, the data type of this property is Double |
| SiteCustomParameters | In this property, the user can add Custom parameters. |

The main functions and procedures of this class are:

| function/procedure| Description  |
| ---      |:---         |
| LoadData | Load the information received in the parameter into the object.|
| AddCustomParameter | Add a parameter |
| ClearCustomParameters | Delete all the custom parameters |
