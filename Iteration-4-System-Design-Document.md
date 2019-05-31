# **System Design Document (SDD)**
##  **1.Introduction**
### **i.Purpose of the system**
In this project our purpose is to developed a 2D souls-like platformer game which challenge players reflexes,speeds and dedications.
### **ii.Design goals**
The game is easily reachable and playable for everybody. You can see mapping of hardware, persistent data management and boundary conditions at the bottom of the page. There is no access control policy and global control flow because playing this game is so simple you can start playing when you click play game at main menu.
### **iii.Definitions, acronyms, and abbreviations**
Start Game
			It will start a new run.
		Controls
			Shows keybindings for character movements.
		Settings
			Configure settings like sound volume.
		Main Menu
			Return to main menu.
		Exit Game
			Close the game apllication.
### **iv.References**
* Object-Oriented Software Engineering Using UML, Patterns, and Java™ ,Third Edition, Bernd Bruegge & Allen H. Dutoit 
* https://www.projectmanagementdocs.com/template/project-documents/system-design-document
* https://docs.unity3d.com/Manual/class-Camera.html

### **v.Overview**
   This section presents introduction and design goals of the project.
##  **2.Current software architecture**
 Currently we are using C# and Unity for the backend , for frontend we are using assets from Unity Asset Store and JSON for the data interchanged.
##  **3.Proposed software architecture**
### **i.Overview**
This section presents informations about software and hardware parts of the project.
### **ii.Subsystem decomposition**
![](https://user-images.githubusercontent.com/47613498/56460155-e0474980-63a6-11e9-900d-f49a7487285c.png)
### **iii.Hardware/software mapping**
 In hardware/software mapping, our program work on each client computer. We don't need server machine because our game data stored in own device.Our software part (game program) fully run on the hardware part (loaded device).
### **iv.Persistent data management**
For keep players settings choice we have used JSON.Our JSON schema ara posted below. <br>

![](https://user-images.githubusercontent.com/47613498/58382196-23ad5d00-7fd0-11e9-9dc6-a42c44d39062.png)

### **v.Access control and security**
There is no access control and security in our game.Since we do not gather any information from user.
### **vi.Global software control**
There is no Global Software Control in our game.
###  **vii.Boundary conditions**
When you open the game you can see Main Menu at the begining then you should click "Start Game" option. After that the map has initialized and you can start playing. When you die during a level you will go back to the Main Menu directly. After that you can play again or shutdown the game. 
##  **4.Subsystem services**
We are using 2 part of subsystem services , first one is interface part it includes "Play Game" option. Second one is "Application Logic" part it includes "World , Actor , Static Object , Time and Level" parts.
## **Glossary**
**2D** :abbreviation for two-dimensional <br>
**Platformer**: Platform games, or platformers, are a video game genre and subgenre of action game. In a platformer the player controlled character must jump and climb between suspended platforms while avoiding obstacles. <br>
**Soul-like**:A game that features elements similar to the game Dark Souls. e.g. skill based, steep difficulty,punishing deaths. <br>
**Boundary Conditions**:  System initialization and shutdown often represent much of
the complexity of a system, especially in a distributed environment. Initialization,
shutdown, and exception handling have an impact on the interface of all subsystems.<br>
**Hardware/Software Mapping**: Addressing hardware/software mapping issues
often leads to the definition of additional subsystems dedicated to moving data from
one node to another, dealing with concurrency, and reliability issues.<br>
**Persistent Data Management**: Persistent data represents a bottleneck in the system on
many different fronts: most functionality in system is concerned with creating or
manipulating persistent data.<br>
**Global Control Flow**: The choice of control flow has
an impact on the interfaces of subsystems. If an event-driven control flow is selected,
subsystems will provide event handlers. If threads are selected, subsystems must
guarantee mutual exclusion in critical sections.<br>