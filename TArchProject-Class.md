
***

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
| Stories  | This property is a composition with an object of the TArcStories class, which stores the project's reference Stories. |
| Status   | Indicates the status of the project: Stand By, Select, New Element, Starting Element, Edit Element, Finishing Element; used in building and editing elements in the scene|
| ElementHandled | This property indicates which element is being manipulated.|
| Enviroment | Indicates the type of active environment, whether it is 3D, Plan, Section, Elevation and so on. |
| Building3D | A composition is stored here with an object of the TArcBuilding class, which will represent the Building in 3D |
| BuildingPlan | A composition is stored here with an object of the TArcBuilding class, which will represent the Building in Plan |
| ProjectInfo | In this object we load the project information. see more at TarchProjectInfo |
| Layers | In this property we have a composition with an aggregation of objects, a collection class, in this case Layers. |
| LayersSet | Here is a set of compositions, see more at TArcLayersSet |
| GraphicResources | Here the project loads an object that contains all the graphical resources it uses. |
