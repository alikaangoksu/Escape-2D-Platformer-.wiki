# **Team Members**
Ali Kaan Göksu <br>
Kazım Ataol Özüseven <br>
Kemal Berke Saka
# **Table of Contents**
* [Vision Statement](https://github.com/alikaangoksu/ceng396-software-engineering/wiki/Iteration-2:-Design#vision-statement)
* [Feature List](https://github.com/alikaangoksu/ceng396-software-engineering/wiki/Iteration-2:-Design#feature-list)
* [Use Case Diagram](https://github.com/alikaangoksu/ceng396-software-engineering/wiki/Iteration-2:-Design#use-case-diagram)
* [UML Class Diagram](https://github.com/alikaangoksu/ceng396-software-engineering/wiki/Iteration-2%3A-Design/#uml-class-diagram)
* [UI Sketches](https://github.com/alikaangoksu/ceng396-software-engineering/wiki/Iteration-2:-Design#ui-sketches)
* [Key Use Cases](https://github.com/alikaangoksu/ceng396-software-engineering/wiki/Iteration-2:-Design#key-use-cases)
* [Architecture](https://github.com/alikaangoksu/ceng396-software-engineering/wiki/Iteration-2:-Design#architecture)
* [Initial Code](https://github.com/alikaangoksu/ceng396-software-engineering/wiki/Iteration-2:-Design#initial-code)
# **Vision Statement**
Our goal is create a PC based 2D souls-like platformer game. We aim to challenge players reflexes,speeds and dedications.  In this game player would not be able choice difficulty level. Gameplay-wise player controls character animations with arrow buttons. Game will be consist of consecutive levels. For each level player must reach exit portal in given time while avoiding collisions with enemies and obstacles. If player take a damage or time countdown reaches zero game will over and player must play again from first level. Therefore, there will not a level choice either.
# **Feature List**
* **Beat time** <br>
It will record how much time spend for finishing the game.
* **Collectable** <br>
To pass through portal player must collect three coin which spread on each level.
* **Death Counter** <br>
Count how many times you died in this run. 
* **Settings Menu** <br>
Changing quality,master volume and sound effect volume.
# **Use Case Diagram**
![](https://user-images.githubusercontent.com/47613498/54433573-43f1ad80-473d-11e9-96aa-b98e382f9134.png)
#  **UML Class Diagram**
![](https://user-images.githubusercontent.com/47613498/55108187-1107cc00-50e4-11e9-9ec2-8722d1b9af17.jpg)
#  **UI Sketches**
 * **Start/Main Menu** <br>
![](https://user-images.githubusercontent.com/47613498/54433675-831ffe80-473d-11e9-92c6-00806f41ec9f.png)
 * **Game Over Menu** <br>
![](https://user-images.githubusercontent.com/47613498/54433684-861aef00-473d-11e9-9df4-8a6c7a65d173.png)
* **Winning Menu** <br>
![](https://user-images.githubusercontent.com/47613498/54433673-81563b00-473d-11e9-887b-232dfc9751c2.png)
* **Controls** <br>
![](https://user-images.githubusercontent.com/47613498/54433686-87e4b280-473d-11e9-83ce-968944d39422.png)
* **Sample Game Overview** <br>
![](https://user-images.githubusercontent.com/47613498/54433689-887d4900-473d-11e9-9742-442432f507f7.png)
# **Key Use Cases**
## **Settings Menu** <br>
1.Player clicks Settings button from main menu. <br>
2.Player can changing master volume and sound effect volume by using sidebar.<br>
 ## **Play Game** <br>
1.Player click Start Game button.<br>
2.Player can interact seamless game flow . <br>
3.After game is over,user gets button to return Main Menu. <br>
## **Pause Menu** <br>
1.While game paused player get a menu which include resume and exit. <br>
2.(Optional) Player click exit button and return to Main Menu. <br>

# **Architecture** 
We are going to developed 2D Platformer game for PC. For this game we will use Unity Game Engine.Therefore, we will be using C# on Microsoft Visual Studio 2017. We will use Unity Assets for user interface design of game.

## **Backend:**
* C# 
* Unity

## **Frontend:**
* Assets from Unity Asset Store
# **Initial Code**
Here is the [link](https://github.com/alikaangoksu/ceng396-software-engineering/blob/master/prototyping/PlayerMovement.cs) for the initial code for character movements.