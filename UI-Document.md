# **User Interface Document**

## Introduction

From the point of view of the user interface, we’ll reply the original interface, the scope of this projects focus on the single player mode, excluding some options such as multi-player, map editor, tutorial, and campaign mode. 

### Purpose of the Document:

This document provides a description of the Age of Champions User interface. The main purpose of this document is to provide all necessary knowledge for the development of the application UI, going from a top-level view to more detailed aspects of its interface.

### Organisation of the document:

the document is organised as follows:

1. Introduction: purpose of UI document and organization of its contents
2. Structure: Age of Champions UI Flow chart and scenes contents.
3. Main menu
4. Standard Game Screen
5. Saved Games Screen
6. In-Game interface
	- Top bar elements
	- Action panel
	- Selection  panel
	- Mini map
	- Game menu
7. Game Statistics

## Structure

Since the first Age of Empires, Microsoft showed us clear and well displayed information of every option in the game including a HUD with action panel, selection panel, mini map, options bar and a display of extra information like statics and clarifications of how the player should proceed.

Our purpose is to reproduce the same stile adapting it to our new features and restrictions. As this project is a reduced version of AOE II with a special feature (champions), the player options will be restricted to Standard Game (single player) and the possibility to save and load games.

### UI Flow chart:

The multiple UI scenes will interact between them following this loop: main menu → standard game/saved games → match →statistics → main menu.

![](http://i.imgur.com/FDK1zfX.png)

### Scenes and its contents:

Scenes and its contents:
	Main menu: initial screen with options, functionality added to single player, credits and exit 	button.
	Standard Game: screen with the settings for the game, the player can modify some of them.
	Saved Games: list of saved games that can be loaded/saved.
	Match: in game HUD (information bar, Actions panel, Selection panel and mini map).
	Statistics: display of detailed information about last game.

## Main Menu

When Age of Champions is started, the initial screen or main menu will appear with different options available such as single player, credits or exit application. 

![](http://i.imgur.com/HM6GonH.png)

### Main Menu workflow:

![](http://i.imgur.com/AMh2tgQ.png)

### Buttons:

Single Player: active single player options (Standard Game and Load Game).
Credits: shows an image related to game information, members, original game and acknowledgement.
Exit: close Age of Champions.
Standard Game: activate Standard Game scene and disable main menu.
Saved Games: activate Saved Games and disable main menu.

There are other buttons like tutorial, multi player, map editor and settings but no functionality will be added to them.

## Standard Game

Used to modify the settings of a standard match, change civilization, maxim population, map size and more. Most of them will be fixed because the lack of time to develop all the original game options. 

The options fixed are related to map configuration, amount of civilizations to select and opponents available (just one, and predefined).

![](http://i.imgur.com/WSIdSlM.png)

### Standard Game Workflow:

![](http://i.imgur.com/FcnN0Ok.png)

### Buttons:

Civilization Tree: active screen with actual civilization technology tree. It have start game and standard game button.
Start Game: load the settings to an xml and charge the game assets.
Cancel: go back to main menu scene.
Reset Settings: reset all game settings.

### Pop up Menu:

Each game setting will be a selection between the options that will appear as a pop up menu. Fixed settings will have only one option, default one.

## Saved Games

While playing Standard Game the player can save a game and store game data in a xml file. This  game can be loaded selecting the option Saved Games from the Single player menu and the match you want to continue playing.

In the Saved Games screen there’s a list of the saved matches and a display of the selected match information below. The buttons Ok/Delete/Cancel are shown in the bottom of the screen as buttons.

![](http://i.imgur.com/O3Oxkjp.png)

### Saved Games Workflow:

![](http://i.imgur.com/m5O7ZMn.png)

### Buttons:

Ok button: load selected saved game.
Cancel: go back to main menu.
Delete: erase selected saved game.

### List:

Saved Games list: works similar to pop up menu, can change selected option with left click or with Up/Down arrows. Below this list there is always a display of selected game information.

## In-Game UI

To make things easy we’ll split In-Game UI (HUD) in four panels by functionality:

1. Game Panel.
2. Action Panel.
3. Selection Panel.
4. Mini map Panel.

![](http://i.imgur.com/eYMJETM.png)

### HUD Workflow:

![](http://i.imgur.com/tRsNTpX.png)

#
### Game Panel:

It have two own panels:

First one displays player information such as resources, population and actual age. Placed in the top left corner, it’s a non interactive panel. 

![](http://i.imgur.com/LGzJv7c.png)

The other related to Game options: quests, diplomacy, game menu. Placed in the top right corner, only game menu will be usable.

![](http://i.imgur.com/gzERkt0.png)

#### Game Menu:

Pause the game and displays all available options. The options we want to give access to are:

- Quit current game: back to main menu.
- Save: save actual game.
- Load: load game, actual game will be lost.
- Restart: restart game with same settings.
- Cancel: close game menu.

![Imgur](http://i.imgur.com/dfnijFm.png)

#
### Action Panel:

Located at the bottom left from the game scene, it contains different actions for every element types. There are 3 different panels:

- Villager Panel: specific for villager, commands are focused on constructions available to build.
- Unit Panel: military commands, such as form, defend or attack. 
- Buildings Panels: actions related to unit or buildings updates and production of units.

Note: to let the player notice the action selected, the mouse texture will be changed acording to the action.

![](http://i.imgur.com/mMX3M9F.png)

#
### Selection Panel:

Depending of the element type one or other profile will be shown at this panel.

Profiles: 

- Single Unit: the panel will show a full profile, the information it tell us are: unit icon, name, life and life bar, attack, armour, resources carried (villagers), civilization, player and diplomacy.

- Group Selected: if more than one unit is selected, it will print the units selected icon and life bar in a row line or two if there’s a lot of them. Only own units can be selected as group.
	
- Buildings: only one building can be selected. Panel displays basic profile, similar to Single Unit profile, it can have production queue, similar to group selected display.

Note that the information shown change with the unit and building type.

![](http://i.imgur.com/TBe5pRd.png)

#
### Mini Map Panel:

Located in the bottom right of the game screen. Map with different options, some of them display information adobe the mini map as text.

Map view:
- Visible area: area inside the range of view of units/buildings.
- Seen area: area explored by the units but outside the range of view of the player.
- Unexplored area: painted in black is the zone the player haven’t explored yet.

It have different options that can change what the player see with the map.

Information displayed:
- Normal: shows map view, units, buildings and resources, displays player and opponent score.
- Units: only show basic map view with units, also display player units adobe mini map.
- Resources: only show basic map view plus resources seen, displays units focused on getting resources.

![](http://i.imgur.com/AUZwhtL.png)

#
## [Previous](https://github.com/DeamonRealm/Age_of_Empires_II/wiki/General-analysis-of-the-game) [Next](https://github.com/DeamonRealm/Age_of_Empires_II/wiki/Audio-Bible)