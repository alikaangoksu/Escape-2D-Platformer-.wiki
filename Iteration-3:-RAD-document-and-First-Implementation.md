# 1.Introduction
## i.Purpose of the system
In this project our purpose is to developed a 2D souls-like platformer game which challenge players reflexes,speeds and dedications.
## ii.Scope of the system
This is a game which aimed to player lead the main character to the exit portals in each level in given time limit while avoid enemies,traps and obstacles.  
## iii.Objectives and success criteria of the project
Objective of this game is provides player a chance to test his/her limits on unique designed levels.Our success criteria in this game is provide to good player experience.
## iv.Definitions, acronyms, and abbreviations
* Start Game
   * It will start a new run.
* Controls
   * Shows keybindings for character movements.
* Settings
   * Configure settings like sound volume.
* Main Menu
   * Return to main menu.
* Exit Game
   * Close the game apllication. 
## v.References
* http://www.idmaajournal.org/2016/06/using-platform-adventure-mechanics-for-gamification-research/
* https://unity3d.com/learn/tutorials/s/2d-game-creation
* https://www.tutorialspoint.com/csharp/
# 2.Current System
No system is in place.
# 3.Proposed System
## i.Overview
This section presents a functional overview of the system
## ii.Functional requirements
* Player can access main menu.
* Player can adjust settings.
* Player can view character controls.
* Player can pause the game.
* Player can resume the game.
* Player can exit from the game.
## iii.Non Functional requirements
### a.Usability
* Since its a souls-like game player needs some experience for advance to further levels.
* User Interface of game will be basic so it will be familiar to players.
### b.Reliability
* It will be highly reliable game since we do not take any personal information from user.
* Restarting system cause you start the game from beginning since there are no load or level select option.
### c.Performance
* There are time limit for each level.
* Only one concurrent user permitted since the game is singleplayer.
* This is not online game so we do not expect having latency.

### d.Supportability
* We planning extend our game with new levels.
* Developers maintain the game progress.
* We planning import the game to Android.
### e.Implementation
* The implementation of the game will be on C#.
* We use Unity Game Engine as engine.
### f.Interface
* Game will interact with Unity Game Engine.
### g.Packaging
* We expect hundreds of installation for this game.
* There is no constraints on installation.
### h.Legal
For now our games does not have commercial purposes so there is no legal requirements or liabilities.
## iv.System Models
### a.Scenarios
There is only one scenario.When you start to playing the game you will spawn on starting portal,
and then you must collect coins for opening to exit portal. Of course, you will face with some difficulties which 
are obstacles, traps and enemies. In addition, you will race versus time. If you skip all of these and reach to exit portal you will pass to next level.
Else if you fail on anywhere you must starting from first level.You had only one chance. Good luck.
### b.Use case model
![](https://user-images.githubusercontent.com/47613498/55683918-fb00d380-594d-11e9-84f2-e4c39c4299c4.png)
### c.Object model
![](https://user-images.githubusercontent.com/47613498/55685135-60a78c80-595b-11e9-9fca-495885d1b1c5.png)
### d.Dynamic model
![](https://user-images.githubusercontent.com/47613498/58383550-f9b06680-7fe0-11e9-8c03-2f88aee5d8b8.png)

![](https://user-images.githubusercontent.com/47613498/58383549-f9b06680-7fe0-11e9-9c30-e3acfc30f2f7.png)

### e.User interface
![](https://user-images.githubusercontent.com/47613498/54433675-831ffe80-473d-11e9-92c6-00806f41ec9f.png)
# 4.Glossary
**2D** :abbreviation for two-dimensional <br>
**Level**: Each of a series of stages of increasing difficulty through which a player may progress, completing one stage in order to reach the next. <br>
**Obstacle:** Something that blocks you so that movement, going forward, or action is prevented or made more difficult<br>
**Platformer**: Platform games, or platformers, are a video game genre and subgenre of action game. In a platformer the player controlled character must jump and climb between suspended platforms while avoiding obstacles. <br>
**Portal**:a hole connected from one point to the next. <br>
**Soul-like**:A game that features elements similar to the game Dark Souls. 
e.g. skill based, steep difficulty,punishing deaths. <br>
**Traps**:Something by which one is caught or stopped unawares <br>
**Unity Game Engine**:Unity is a cross-platform real-time engine developed by Unity Technologies. 
