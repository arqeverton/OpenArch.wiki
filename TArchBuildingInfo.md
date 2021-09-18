`class:`\
TArchBuildingInfo

`unit:`\
[OpenArchProjectInfo.pas](https://github.com/arqeverton/OpenArch/blob/main/Source/Project/OpenArchProjectInfo.pas)

`folder:`\
[Project](https://github.com/arqeverton/OpenArch/wiki/Project)

***
This class stores the information inherent in the projected building.

Main properties and variables:

| Property | Description  |
| ---      |:---         |
| BuildingName | The name of the building. |
| BuildingDescription | A brief description |
| BuildingID | ID property |
| BuildingCustomParameters | In this property, the user can add custom parameters. |

The main functions and procedures of this class are:

| function/procedure| Description  |
| ---      |:---         |
| LoadData | Load the information received in the parameter into the object.|
| AddCustomParameter | Add a parameter |
| ClearCustomParameters | Delete all the custom parameters |
