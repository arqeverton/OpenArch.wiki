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