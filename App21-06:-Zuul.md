# App21-06: Zuul Game - Console Application

## Description (10 Marks)
This game is based on the console based game **Colossal Cave Adventure** by **Will Crowther (1975)**. In this game, the player can navigate between areas of a small village to find and collect gold. The village consists of 8 main areas: the park, forest, cave, theatre, pub, barber, bank and the town centre. Each area contains 1 gold that the player needs to find in order to win the game. The player will need to make use of items, that can be found throughout the game, in order to find all 8 of the gold in order to win the game. Once the player's score reaches 40 (5 for each gold) then they will win the game. 

## User Requirements (10 Marks)
I have been tasked with creating a new small version of Zuul to use as a proof of concept.

 - The game must contain a map with the following locations: park, forest, cave, town centre, pub, theatre, bank, barber and market.
 - The player must be able to collect the following items: gold, torch, flowers and coin.
 - The torch must be used to light up the cave so the player can collect the gold, in the cave. 
 - The flowers must be used to distract the bees in the forest, so the player can collect the gold.
 - The coin must be used to give to the barber, to collect the gold.
 - The player must be able to win the game by collecting all of the gold in each room.
 - The game must contain commands to: talk to people, collect items, use items and to give help to the player
 - The player must be able to lose the game by failing to collect all of the gold within 15 minutes

## Zuul Locations (10 Marks)
![Zuul Starting Locations](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app216-zuul/Map.png)

## Software Design (20 Marks)

### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game.  
This can be reversed engineered or created from scratch before coding is completed.* 

![Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06%20Use%20Cases.jpg)  

### UML Class Diagram (20 marks for 10 classes)

![Class Diagram](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app216-zuul/Class%20Diagram.png)

## Black Box Testing (20 marks for 20 Black Box Tests)
| Test No | Proposed Test                                     | Data Entered                             | Expected Result                                        | Actual Result                                        | Comments |
|:-------:|---------------------------------------------------|------------------------------------------|--------------------------------------------------------|------------------------------------------------------|----------|
|   01    | Go north from park                                | "go north" from park                     | The player will enter the forest                       | The player entered the forest                        |          |
|   02    | Go east from forest                               | "go east" from forest                    | The player will enter the cave                         | The player entered the cave                          |          |
|   03    | Go west from cave                                 | "go west" from cave                      | The player will enter the forest                       | The player entered the forest                        |          |
|   04    | Go south from forest                              | "go south" from forest                   | The player will enter the park                         | The player entered the park                          |          |
|   05    | Go west from park                                 | "go west" from park                      | The player will enter the town centre                  | The player entered the town centre                   |          |
|   06    | Go south from town centre                         | "go south" from town centre              | The player will enter the market                       | The player entered the market                        |          |
|   07    | Go north from market                              | "go north" from market                   | The player will enter the town centre                  | The player entered the town centre                   |          |
|   08    | Go south west from town centre                    | "go south-west" from town centre         | The player will enter the theatre                      | The player entered the theatre                       |          |
|   09    | Go north east from theatre                        | "go north-east" from the theatre         | The player will enter the town centre                  | The player entered the town centre                   |          |
|   10    | Go west from town centre                          | "go west" from town centre               | The player will enter the pub                          | The player entered the pub                           |          |
|   11    | Go east from pub                                  | "go east" from pub                       | The player will enter the town centre                  | The player entered the town centre                   |          |
|   12    | Go north west from town centre                    | "go north-west" from the the town centre | The player will enter the bank                         | The player entered the bank                          |          |
|   13    | Go south east from the bank                       | "go south-east" from the pub             | The player will enter the town centre                  | The player entered the town centre                   |          |
|   14    | Go north from the town centre                     | "go north" from the town centre          | The player will enter the market                       | The player entered the market                        |          |
|   15    | Go south from the market                          | go "south" from the market               | The player will enter the town centre                  | The player entered the town centre                   |          |
|   16    | The player can talk to the flower salesman        | "talk flower-salesman" in the barber     | The game will output "You can take these flowers. "    | The game outputted "You can take these flowers. "    |          |
|   17    | The player can take the flowers                   | "take flowers" in the market             | The flowers will be placed in their inventory          | The flowers entered the player's inventory           |          |
|   18    | The player can use the flowers                    | "use flowers" in the forest              | The bees will move and gold will be added to the room  | The bees moved and the gold was added to the room    |          |
|   19    | The game is won when the player collects all gold | "take gold" in all rooms                 | The game will output "You have won the game! "         | The game outputted "You have won the game! "         |          |
|   20    | The game is lost once 15 minutes pass             | "help" after waiting 15 minutes          | The game will output "Game over! Thanks for playing. " | The game outputted "Game Over! Thanks for playing. " |          |

## Game Walkthroughs (Testing 40% of total)
1. [Going into each of the rooms](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app216-zuul/Walkthrough%201.txt)
2. [Winning the game](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app216-zuul/Walkthrough.txt)
3. [Loosing the game](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app216-zuul/Walkthrough%20-%20Lose%20Game.txt)
4. [Picking up each item](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app216-zuul/Walkthrough.txt)
5. [Using each item](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app216-zuul/Walkthrough.txt)
6. [Using each command word](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app216-zuul/Walkthrough%20-%20All%20commands.txt)
7. [Updating the player status and score](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app216-zuul/Walkthrough.txt)

## Programming Issues (20 marks for 10 issues)
1. [Cannot Exit Park](https://github.com/Josh-Sweeney/BlueJApps/issues/1)
2. [Forest to Cave exit should be east according to the map](https://github.com/Josh-Sweeney/BlueJApps/issues/2)
3. [Incorrect town centre exits](https://github.com/Josh-Sweeney/BlueJApps/issues/3)
4. [Take item command not working](https://github.com/Josh-Sweeney/BlueJApps/issues/4)
5. [Cannot exit from forest to park](https://github.com/Josh-Sweeney/BlueJApps/issues/5)
6. [Exit descriptions are incorrect](https://github.com/Josh-Sweeney/BlueJApps/issues/6)
7. [Cannot exit from cave to forest](https://github.com/Josh-Sweeney/BlueJApps/issues/7)
8. [Cannot exit from town centre](https://github.com/Josh-Sweeney/BlueJApps/issues/8)
9. [Cannot exit from Market](https://github.com/Josh-Sweeney/BlueJApps/issues/9)
10. [Cannot exit from Barber](https://github.com/Josh-Sweeney/BlueJApps/issues/10)

## Application Evaluation (10 Marks for 5 improvements)
My application met the client requirements, however there are improvements I could make to extend / improve the functionality of the game:

1. Using a Graphical User Interface would improve the user experience as they would be able to visualise where they are and what they can do in each room.
2. Adding sound effect and music could improve the user experience to help the user understand what consequences their actions have as well as increasing their immersion in the game.
3. Adding colour to the game, such as colouring the text of items, could improve the user experience as the objectives of the game would become more apparent.
4. Adding more hazards to the games, such as enemies, would extend the game as well as adding a level of difficulty as the player would have to defeat the enemies to progress.
5. In addition to the previous point, adding more items and commands such as a sword and attack command would extend the game allowing the player to attack enemies, improving the overall user experience of the game. 