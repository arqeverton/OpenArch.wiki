`class:`\
TArchCustomerInfo

`unit:`\
[OpenArchProjectInfo.pas](https://github.com/arqeverton/OpenArch/blob/main/Source/Project/OpenArchProjectInfo.pas)

`folder:`\
[Project](https://github.com/arqeverton/OpenArch/wiki/Project)

***
This class carries information about the customer, owner of the project.

Main properties and variables:

| Property | Description  |
| ---      |:---         |
| CustomerName| Name of the Customer |
| CustomerID | ID of the Customer |
| CustomerEmail | Customer's Email (for future comunication). |
| CustomerCustomParameters | In this property, the user can add Custom parameters. |

The main functions and procedures of this class are:

| function/procedure| Description  |
| ---      |:---         |
| LoadData | Load the information received in the parameter into the object.|
| AddCustomParameter | Add a parameter |
| ClearCustomParameters | Delete all the custom parameters |
