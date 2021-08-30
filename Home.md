**Welcome to the OpenArch wiki!**

# Overview
The OpenArch Project is an Open Source software to develop Architectural Projects.
It's written in **Object Pascal Language**, and use The OpenGL and GLScene Library to represent the graphics of the Project.

# The Structure of OpenArch
The choice for the GLScene library seemed natural, as GLScene works with an organized and hierarchical structure of the Scene, which was preponderant to simulate a 3D enviroment to show buildings elements.

## The Project Object:
The entire building project is managed by an object of the [TArchProject](https://github.com/arqeverton/OpenArch/wiki/TArchProject-Class) class, which has the function of loading and saving information from a .oap file.
The .oap file stores all the information about a project, such as Customer; Sites; Stories; Walls, Floors, Slabs, Doors, Windows and etc.
To start understanding the **OpenArch Project**, start by studying the [TArchProject](https://github.com/arqeverton/OpenArch/wiki/TArchProject-Class) class.



