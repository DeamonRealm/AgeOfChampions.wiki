#Tech Document

##Code Style

The code will respect all the next rules in order to generate a familiar code style for all the team members:

- Defines are written in snake case and all caps. `Ex: #define MAX_VALUE`
- Enums are written in snake case and all caps. `Ex: enum ENTIY_TYPE`
- Classes can be written in camel case and snake case. `Ex: class AnimationBlock or Animation_Block`
- Variables are written in snake case. `Ex: unsigned int rect_size`
- Functions are written in camel case. `Ex: void RectSize()`
- Module files are written in camel case. `Ex: FileSystem.h`
- The rest of files are written in snake case. `Ex: Iso_Primitive.h`
- Ternary operator can only be used in short lines. `Ex: IsEnemy() ? Damage() : Health `

All the classes respect the next structure:

<a href='http://www.subirimagenes.com/imagen-classstructorder-9700582.html'><img src='http://s2.subirimagenes.com/imagen/previo/thump_9700582classstructorder.png' alt='subir imagenes' border='0'></a>

##Branching Policy

####Several bugs case:
- If the program has several bugs that have to be solved early a branch will be created to generate a safe framework where solve the critical bugs. Later the created branch will be merged with the master branch.

####Early release data case:
- If there’s an early release data and is needed to adapt the program temporally to cover all the release contents a release branch will be created. The release branch wouldn’t be merged with the master branch later.


##Target Hardware
###System requirements:
####Minimum Requirements:
- OS: 	Window XP 32

- Intel CPU: 	Pentium 4 1.3GHz

- AMD CPU:	Athlon MP

- Nvidia Graphics Card:	GeForce6200

- AMD Graphics Card:	Radeon X1300

- VRAM:		128MB

- Direct X:	DirectX 9

- Hard Disk Space:	1GB

####Recommended Requirements:
- OS: 	Window Vista 32 or latter

- Intel CPU: 	Celeron E1200 Dual-Core 1.6Hz or better

- AMD CPU:	Athlon 64 X2 Dual Core 3600+ or better

- Nvidia Graphics Card:	GeForce 6600 GT or better

- AMD Graphics Card:	Radeon HD 4350

- VRAM:		256MB

- Direct X:	DirectX 9 or later

- Hard Disk Space:	2GB

##Code Structure

The code is structured around the App class which manages all the modules in the game loop calling their awake, pre-update, update, post-update and cleanup methods.

The next UML is a schematic representation of the game structure, so the UML don’t contain all the methods and attributes of the classes, just the most important to understand the general structure. 

[UML](https://creately.com/diagram/izz7f1ve1/mvNTVlt9THmKPxeH9Xbpevtqcw%3D=)

##Build Delivery Method
Builds will be delivered in Github with the name of the version and a short description of the build like the version and the new contents. 

Any build contains a readme text file where all the build contents are defined. Readme structure:
- Mention of all the libraries used
- Version of the game build
- Contents of the previous build
- Build new contents
- Controls

##Game Versions

###Vertical Slice 0.1:
- Updates

        - [0.1.1] All basic units sprites

        - [0.1.2] Module Animation

        - [0.1.3] Town Center Printed

        - [0.1.4] Villager moving (arrow keys)

        - [0.1.5] Console

        - [0.1.6] Principal Menu UI

- Release Date `06/03/2017`

 
 
### Alpha 0.5:
- Updates

        - [0.5.1] Resources Recollection

        - [0.5.2] Building

        - [0.5.3] Basic Units Factory

        - [0.5.4] Units Selection

        - [0.5.5] UI selected units icons

        - [0.5.6] Pathfinding 

        - [0.5.7] Military Formations

        - [0.5.8] Fight System

        - [0.5.9] Villager Audios

- Release Date `06/04/2017`


### Beta 0.8:
- Updates

        - [0.8.1] Enemy AI

        - [0.8.2] Champions

        - [0.8.3] Fog of War

        - [0.8.4] Portals

        - [0.8.5] All Audio implemented

        - [0.8.6] Minimap 

        - [0.8.7] Buffs/Debuffs system

        - [0.8.8] Market


- Release Date `15/05/2017`


### Gold 1.0:
- Updates

        - [1.0.1] All detected bugs fixed

        - [1.0.2] General polishing

- Release Date `29/05/2017`
