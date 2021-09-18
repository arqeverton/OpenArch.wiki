`class:`\
TArchDesignerInfo

`unit:`\
[OpenArchProjectInfo.pas](https://github.com/arqeverton/OpenArch/blob/main/Source/Project/OpenArchProjectInfo.pas)

`folder:`\
[Project](https://github.com/arqeverton/OpenArch/wiki/Project)

***
This class stores information about the project designer.
Main properties and variables:

| Property | Description  |
| ---      |:---         |
| DesignerName | Name of Designer |
| DesignerIDRegister | Designer's ID Register |
| DesignerCustomParameters | In this property, the user can add Custom parameters. |

The main functions and procedures of this class are:

| function/procedure| Description  |
| ---      |:---         |
| LoadData | Load the information received in the parameter into the object.|
| AddCustomParameter | Add a parameter |
| ClearCustomParameters | Delete all the custom parameters |