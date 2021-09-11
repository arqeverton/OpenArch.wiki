`class:`\
TArchSceneStory

`unit:`\
OpenArchStory.pas 

`branch:`\
Project

***
This class represents objects that correspond to a Story in the Virtual building (3D, Plant and Etc.). So it needs to be an object that is "insert" into a TGLScene class. In the code we'll see that it descends from a TArchEntity class (which in turn descends from a basic native GLScene object).
Thus, this class allows child objects to be added to It, which will correspond to the building elements belonging to this Story.

In addition to the properties, functions, and procedures that the [TArchStory](https://github.com/arqeverton/OpenArch/wiki/TArchStory) class contains, the TArcSceneStory class carries the following:

| Property | Description |
| --- | --- |
| Camera | This property returns an object of type TArchCamera. Every TArchSceneStory contains a Camera object, which serves to visualize (in Plan) this floor. |
| Walls, Slabs, Beams and etc. | Each Story will contain elements aggregating objects according to their types (such as Walls, Slabs, Beams, etc). which makes it easier for counting, selecting and so on. |

| function/procedure | Description |
| --- | --- |
| AddZeroPoint | This procedure adds a small dot to demarcate the 0,0,0 origin of the system. initially this is like an experiment, maybe the best way is to create a cross and etc, but at first a point is created to guide the tests. |
| ChangeState | This function changes the state of a Story. we'll see about this function later. |
| Update | This procedure updates changes between 2D and 3D building. When a change is made in 3D , it triggers this procedure on the other building, causing the Story of the 2D building to become identical to the corresponding Story of the 3D building. |