`class:`\
TArchBuilding

`unit:`\
[OpenArchProject.pas](https://github.com/arqeverton/OpenArch/blob/main/Source/Project/OpenArchProject.pas) 

`folder:`\
[Project](https://github.com/arqeverton/OpenArch/wiki/Project)

***
This class descends from a TGLScene class, taking advantage of its entire infrastructure to create a Virtual Building, which will receive the constructive elements.

The TArcBuilding class object can be of 3D Type, where the elements shown will be in 3D, or in 2D, which will depend on the type of representation shown (Plan, Section, Elevation, etc.).

Each project can have several buildings, which will correspond to the way we will visualize it, such as: in 3D, plan, section and Elevation.

Main properties and variables:

| Property | Description  |
| ---      |:---         |
| Camera | This property returns the building's active camera.|
| SceneStories | This property returns objects of the TArchSceneStory Class. This object is nothing more than an instance in the Building corresponding to the TArchStory of the TArchProject Class. See TArchSceneStory class. |
| Grid3d | This property returns and configures an Object of the TGLXYZGrid class (from the GLScene library), which draws a grid on the scene. |
| EnabledStory | Returns the active SceneStory in the building. |
| FEnviromentType | Indicates the building's representation environment, whether it will be in 3D or 2D |

The main functions and procedures of this class are:

| function/procedure| Description  |
| ---      |:---         |
| ChangeState | This function performs the change of state of the building and returns an object of the TArcMessage class. See more about the TArcMessage class. |
| Update | This procedure Updates the Building, making it equal to the other buildings in the Project. |