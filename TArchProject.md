`class:`\
TArchProject 

`unit:`\
OpenArchProject.pas 

`branch:`\
Project 

***
The TArcProject Class is responsible for managing the Project information loading and saving this information from a .oap file to store them.

At runtime, this information, after being loaded, is available in the instantiated object of this class.
When creating the object, you must pass the path to the file, from which it will read and load the information.

The important properties to stand out from this class are:

| Property | Description  |
| ---      |:---         |
| Stories  | This property is a composition with an object of the [TArchStories](https://github.com/arqeverton/OpenArch/wiki/TArchStories) class, which stores the project's reference Stories. |
| Status   | Indicates the status of the project: Stand By, Select, New Element, Starting Element, Edit Element, Finishing Element; used in building and editing elements in the scene|
| ElementHandled | This property indicates which element is being manipulated.|
| Enviroment | Indicates the type of active environment, whether it is 3D, Plan, Section, Elevation and so on. |
| Building3D | A composition is stored here with an object of the [TArchBuilding](https://github.com/arqeverton/OpenArch/wiki/TArchBuilding) class, which will represent the Building in 3D |
| BuildingPlan | A composition is stored here with an object of the [TArchBuilding](https://github.com/arqeverton/OpenArch/wiki/TArchBuilding) class, which will represent the Building in Plan |
| ProjectInfo | In this object we load the project information. see more at TarchProjectInfo |
| Layers | In this property we have a composition with an aggregation of objects, a collection class, in this case Layers. |
| LayersSet | Here is a set of compositions, see more at TArcLayersSet |
| GraphicResources | Here the project loads an object that contains all the graphical resources it uses. |

Besides these, we have FIOFile, a very important private variable in this class. It stores an object of the [TArchIOStreamFile](https://github.com/arqeverton/OpenArch/wiki/TArchIOStreamFile) class, responsible for loading and saving information in a File.

The most important functions are:

| function/procedure | Description  |
| ---      |:---         |
| LoadData | Procedure that loads data from the .oap file |
| ChangeState | This function serves to transmit information by generic TArchMessage structure.This information must be organized in the following order: <br>Parameter 0 = TArchProjectState - That indicates change of the states.<br> Parameter 1 = TArchElementType - that indicates the element processed.<br> Parameter 2 = TArchContextInfo - Containing information about the viewer |
| CreateBuilding | Procedure that creates the virtual buildings that the project will work on. |
| SetEnabledStory | This procedure configures the Pavement that will be active (available for work) in the project. |

