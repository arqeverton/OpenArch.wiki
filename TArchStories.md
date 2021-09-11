`class:`\
TArchStories

`unit:`\
OpenArchStory.pas 

`branch:`\
Project

***
The object of this class is a collection of other objects of type [TArchStory](https://github.com/arqeverton/OpenArch/wiki/TArchStory). In other words, it stores and manages all Stories of the project.

This class also relates [TArchStory](https://github.com/arqeverton/OpenArch/wiki/TArchStory) objects with objects of the TArchSceneStory class, through another collection of the TArchSceneStories class.

Below are some important properties:

| Property | Description |
| --- | --- |
| FStories | A private variable, which stores an array of objects of type [TArchStory](https://github.com/arqeverton/OpenArch/wiki/TArchStory), represented by the TArchStoryArray class. |
| FSceneStoriesPlan, FSceneStories3D | Private variables, which store objects of the TArchSceneStories class. They link the Project Stories information with Stories in the created virtual buildings (GLScene Structure); |
| Story[Index:Int64] | This property accesses a specific Story that is in the FStories array, through its index. |
| StoryByNum[NumOfStory:Int64] | This property accesses a specific Story that is in the FStories array, through its project number (... -2, -1, 0, 1, 2 ...); |
| StoriesCount | This property returns the number of Stories in the Array; |
| SceneStoriesPlan, SceneStories3D | Accesses the objects of the TArcSceneStories class in FSceneStories3D and FSceneStoriesPlan; |
| StoryEnable | Returns the Edit-enabled Story. |

The main functions and procedures of this class are:

| function/procedure | Description |
| --- | --- |
| GetTopStoryNum | Returns the index in the Array, of the Story that is on Top (the tallest in the building); |
| LoadData | Receives a list of parameters and loads the information received creating Stories; |
| AddStory | Add a Story |
| DelStory | Delete a Story |
| RefreshStories | Updates/Matches information from TArcStories with related TArcSceneStories. this procedure is called after any changes are made to the project stories. |
| SetEnable | Sets a particular Story as edit-enabled. |