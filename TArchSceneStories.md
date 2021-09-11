`class:`\
TArchSceneStories

`unit:`\
OpenArchStory.pas 

`branch:`\
Project

***
This class represents the set of stories in a virtual building, objects of this class are inserted in object properties of the TArchStories Type, which does all the management.

Basically, the same functions, procedures and properties of the TArcStories Class are present in this class.
However, as this is a class that descends from objects that are "insert" in a GLScene context, the [TArchSceneStory](https://github.com/arqeverton/OpenArch/wiki/TArchSceneStory) is inserted as a child object of a TArcSceneStories, and not as an item in an array (a strategy used in TArcStories). This hierarchy generates a productivity gain, allowing the use of all this mechanism already developed in GLScene.