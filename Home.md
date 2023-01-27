# Projectile Blocker
* Chi Ho Lau
* Apinayan Kanenthirarasa

## Desciption
In this 2D game, the player's objective is to avoid being hit my projectiles until the time runs out. Projectiles will be sent towards the player from different directions which they will need to block. This will involve pressing the correct direction keys to block in whichever direction the projectile is coming from.

## Proposed Development
* IDE: Visual Studio Code
* Programming Language: Java
* Game Engine: JavaFX

## Main Features
* Projectiles will be launched towards the player from the left, right and above.
* The player will need to block the projectile before it hits them or they will lose a life.
* The player has 3 lives.
* There is a 30 second countdown timer.

## Win and Lose
* The player can **WIN** the game by blocking the projectiles and having at least 1 life left before the timer runs out.
* The player can **LOSE** the game if they are hit by the projectiles and have no lives left. 

## Concept
Here is a concept sketch of the game as well as the game graphics concept:

![image](https://user-images.githubusercontent.com/114746785/214985782-154b2f70-2dcf-4d8e-9282-5f17ab1e6e24.png)
![image](https://user-images.githubusercontent.com/114746785/214985813-f0d74609-a624-435c-a803-7905299b3017.png)

## Game Assets
Here are the digital hand-drawn graphics used in the game:

### Player
![image](https://user-images.githubusercontent.com/114746785/214984435-6381f83b-c76c-434e-903a-c67e0f6ec35a.png)

### Top Launcher
![image](https://user-images.githubusercontent.com/114746785/214984586-1746cd8b-af23-4ad4-8cd0-98cc3636dee4.png)

### Left Launcher
![image](https://user-images.githubusercontent.com/114746785/214984666-dde38eec-d3af-4879-986a-ed0628eec451.png)

### Right Launcher
![image](https://user-images.githubusercontent.com/114746785/214984677-37ebdebc-2781-4760-99f1-85d2e6b25e65.png)

### Top Projectile
![image](https://user-images.githubusercontent.com/114746785/214985030-7430a61a-7f6f-46d3-ab19-9b37391730e2.png)

### Left Projectile
![image](https://user-images.githubusercontent.com/114746785/214985071-4fbdec85-e95f-44e6-b949-b65c64b3e863.png)

### Right Projectile
![image](https://user-images.githubusercontent.com/114746785/214985144-dc139c2b-2ba3-4cc1-adfb-39335d197f0a.png)

### Background
![image](https://user-images.githubusercontent.com/114746785/214984412-a4eee7cf-ad30-457c-a2a8-3540923b0ad8.png)

## Classes
Here are some of the classes in the game and what their purpose is:

* **Main Menu** – Creates a menu that allows you to open the game or close the game.​
* **Player** – Contains the information of the player (lives, hitbox) and determines if the player is blocking and their direction​.
* **Game** – Creates the stage where the game will be played and all major functions for gameplay (collision checking, projectile creation, etc.)​.
* **Projectile** – Contains information on the projectile (speed, hitbox, direction)​.
* **End Screen** – Creates a menu at the end of the screen that can send you back to the main menu and tells you if you won or lost.​

## Development
* During development we had a problem when inserting the different graphic assets into the game. The images would become distorted. We solved this problem by rescaling the game assets and changing the hitboxes of the objects to fit the aspect ratio of the images.​

* Initially, when projectiles would collide with the player, the projectiles would not disappear immediately (it still lingered for some ticks), causing the player to lose all their lives. This was solved by altering the while loop this was happening in to remove the projectiles immediately. ​
## Testing Screenshots
Here are screenshots from testing the game:

### Main Menu
![image](https://user-images.githubusercontent.com/114746785/214987433-1ecd4888-d55f-48d6-95c2-7e1c64ca490e.png)

### Number of Lives and Timer
![image](https://user-images.githubusercontent.com/114746785/214987503-20f484de-32d0-4e3c-a211-996074c4115c.png)

### Wining the Game
![image](https://user-images.githubusercontent.com/114746785/214987634-de35fddf-8aba-4969-bc18-3070b6f4c021.png)

### Losing the game
![image](https://user-images.githubusercontent.com/114746785/214987662-2bd04d06-21f5-4214-94bb-c61e2c6909b4.png)

### Return Button
![image](https://user-images.githubusercontent.com/114746785/214987722-e966f027-d637-4a72-b4ba-00c915e56a57.png)

## Evaluation
What went well:​
* Functioning game​
* Successfully integrated the game graphics​

Lessons learned:​
* Working as a team to come up with a game concept and creating the game​

​Improvements:​
* Sound effects can be added to the game​
* Visual cue/animations to signify that the player was blocking can be added​

​


