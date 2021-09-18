`class:`\
TArchProjectInfo

`unit:`\
[OpenArchProjectInfo.pas](https://github.com/arqeverton/OpenArch/blob/main/Source/Project/OpenArchProjectInfo.pas)

`folder:`\
[Project](https://github.com/arqeverton/OpenArch/wiki/Project)

***
This class is the main one of this unit. It stores project information, associating objects of [TArchSiteInfo](https://github.com/arqeverton/OpenArch/wiki/TArchSiteInfo), [TArchBuildingInfo](https://github.com/arqeverton/OpenArch/wiki/TArchBuildingInfo), [TArchDesignerInfo](https://github.com/arqeverton/OpenArch/wiki/TArchDesignerInfo), [TArchCustomerInfo](https://github.com/arqeverton/OpenArch/wiki/TArchCustomerInfo) class. It is she who first receives information through the LoadData method and sends the relevant information to the others. To save information in an OpenArch file, it also collects the information from the aforementioned classes, and sends it to the project class.

Main properties and variables:

| Property | Description  |
| ---      |:---         |
| ProjectName | The Name of the project. |
| ProjectDescription | A brief project description. |
| ProjectID | Project Identificator |
| ProjectPhase | This property serves to indicate which phase the project is in. |
| KeyWords | Words that allow you to identify the project in future research |
| Notes | Some notes about project, that the user considers important |
| Siteinfo | A object of the [TArchSiteInfo](https://github.com/arqeverton/OpenArch/wiki/TArchSiteInfo) class |
| BuildingInfo | A object of the [TArchBuildingInfo](https://github.com/arqeverton/OpenArch/wiki/TArchBuildingInfo) class |
| DesignerInfo | A object of the [TArchDesignerInfo](https://github.com/arqeverton/OpenArch/wiki/TArchDesignerInfo) class |
| CustomerInfo | A object of the [TArchCustomerInfo](https://github.com/arqeverton/OpenArch/wiki/TArchCustomerInfo) class |
| TemplateAuthor | Stores information of the template's author |
| CustomParameters | Some custom parameters that the user can add. |

The main functions and procedures of this class are:

| function/procedure| Description  |
| ---      |:---         |
| LoadData | Load the information received in the parameter into the object.|
| AddCustomParameter | Add a parameter |
| ClearCustomParameters | Delete all the custom parameters |
