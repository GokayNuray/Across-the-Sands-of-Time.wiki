# Weekly logs for the project

## 18 March - 24 March
We decided that Gökay creates the project repository and organise the folders on which we will put work in the upcoming weeks.
### Gökay
Created the project and started working on the openGL renderer. Added most boilerplate code which allows rendering simple objects and moving the camera

## 25 March - 31 March
Had a group meeting to distribute the workload 
### Yağmur
Determining how many classes there will be, grouping classes and task distribution
### Gökay
Implemented external model loading.
### Dilara
Started designing the main outlines and UI of the game modes.
### Zeynep İdil
Deciding the what the character enemies, locations and the items will be.


## 1 April - 7 April
Officially started working on our own divisions of the project.
### Dilara
I have fully designed the UI of the game modes and intermediate screens based on the requirements report as well as feedback from my teammates, and created some of the main JFrame classes.
### Furkan
Added the Player class and FPSWeapon abstract class for the FPS gamemode. These classes contain variables and methods for all the players and weapons respectively. Unfinished methods will be fully implemented as soon as possible according to feedback.

## 8 April - 14 April
### Furkan
Added a temporary Vector3D class, a Player class that contains movement and weapon interaction methods, a Bullet class that simulates a bullet using the Vector3D class, and a Game class that will store the basic game loop. Fixed some errors in the FPSWeapon class.
### Zeynep İdil
Created the abstract character class and its subclasses for the five characters that player will use in the combat game mode. The character class contains the methods and variables each character will have while subclasses create the unique locations that the characters will play in.
### Dilara
Finished the templates for many common UI classes, including GameSelectionMenu, CharacterCollection and UserCard. Leaderboard frame was finalised.
### Gökay
Added methods for transforming the objects and creating a rectangular prism object with 2 points. Also did research for the server.

## 15 April - 21 April
Group members were assigned to finish the planning of their own parts of implementation as per the upcoming report deadline.
### Gökay
Created the server on Google Cloud and added methods for connecting to it. A simple version of multiplayer is done which includes rendering other players on the server.
### Dilara
Working on the final version of our UI design report as well as organising group members for the planning and written part of the UML diagrams and Detailed Design report. Assisting team members on the design and implementation of the combat game mode-related code.
### Zeynep İdil
Created the ability class for each character's special ability, armor class for three kinds of armors for the player in the combat mode. Created the player class for the user who will play the combat game.
### Yağmur
Created location class and its subclasses and grouping them specifically for each character

## 22 April - 28 April
Each group member submitted their own version of design reports. Gökay and Dilara put them together by adding the necessary connections for the creation of UML diagrams and written sections.
### Gökay
Created the database on the cloud server. Added login and register methods in the game and handling the user data on both the client and server.
### Zeynep İdil
Created the enemy class which contains the movement methods of the enemy objects and enemy subclasses for the fourth and the fifth characters. 
### Yağmur
Created character class and player class which represents the player and character's subclasses and assigning them to their own battle locations
### Dilara
Minor fixes on the currently existing UI classes as well as creating a LobbyFrame for the FPS mode as per the suggestion on the first version of our UI Design report. Detailed Design report finalised as per the contributions of our respective group members.

## 29 April - 5 May
### Gökay
Created the rest of the server commands and server listener interfaces. Fixed many things in the combat game.
### Furkan
Created the fpsModeServer class that implements the ServerListener interface. Fixed some issues and added new methods to the Bullet and Player classes.
### Dilara
I have finished the CharacterCollection frame outlines and fixed constructors of common UI classes. All of the necessary classes for UI frames/panels were created for future completion. EndGame frame outlines for both modes were finalised. LeaderboardFrame was fixed. Minor fixes in the back-end combat mode classes for compatibility with our UI.

## 6 May- 12 May
Group meeting to fix connections between classes and UI's.
### Gökay
Added animations to the FPS game. Small additions to combat game such as communicating with UI.
### Furkan
Finalised the bullet-player interaction methods, player movement and rotation methods, fixed and made additions to pre-existing methods.
### Dilara
I have gone through all of the Combat mode back-end codes and have fixed/enhanced necessary edits for compatibility with the UI and data storage in our servers. Minor fixes regarding naming of the items, classes, characters and comments were applied for better readibility. ShopFrame and UpgradeShopFrame classes were finalised by adding all of the necessary data-retrieving methods as well as outlooks as per the previous reports and decisions by the teammates. Image creation and editing necessary for a more advanced UI design were finished and implemented, occassionally with the help of friends and AI generators.

## 12 May - 18 May
Last group meeting to decide what to do for the demo and make final touches.
### Gökay
There is not enough place to explain everything. I spent tens of hours to fix everything, do final changes and fixes. I found models, worlds helped my friends in their parts. I also found a way to export our project into an executable file.
### Dilara
InGame frames for both game modes were created, and, of course, finalised over the course of the week. Necessary testings as per the backend part of the game as well as UI-related concerns were done and fixes/enhancements were made accordingly. I have implemented an on-death frame for necessary actions on users' deaths. I have added the character stories as a pop up for every character's first interaction in the game. I have also modified the ReadME page as well as adding a WikiHow for the game.