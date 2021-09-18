`class:`\
Enumerated Types

`unit:`\
[OpenArchTypes.pas](https://github.com/arqeverton/OpenArch/blob/main/Source/Project/OpenArchTypes.pas)

`folder:`\
[Project](https://github.com/arqeverton/OpenArch/wiki/Project)

***
Some data types were created to be able to classify events, actions or states in the project routine. The Object Pascal standard is being used for the Enumerated data types, or the data arry type. Are they:

| Type | Options | Description  |
| ---   |:---   |:---         |
| TArchMouseEvent | meMouseDown, meMouseUp, meMouseMove, meMoseWheel, meMouseWheelUp, meMouseWheelDown, meNoMouse | This type classifies a mouse event when an action is performed with the mouse in the OpenArch project area (2D or 3D). |
| TArchProjectState | psStandBy, psSelect, psNewElement, psStartingElement, psEditElement, psFinishingElement | This type classifies the state of the project. |
| TArchEnviromentType | etFloorPlan, et3d | Indicates which design environment you are working in (2D or 3D and etc.) |
| TArchElementType | etStandBy,etWall ... | 