## Starting a Game
To start the game the player will need to enter the name they want to use and press enter, then the server will find a match and gives the players
the random seed needed to generate the map.
![](https://github.com/cs130-w21/13/blob/6a457d6a1b24c1c835b8f806680a6eea528710d6/docs/screenshots/MainMenu.png)
![](https://github.com/cs130-w21/13/blob/6a457d6a1b24c1c835b8f806680a6eea528710d6/docs/screenshots/ConnectionScreen.png)
## Goal of the Game
The goal of the game is to gain points while traversing a board with robots which the player programs to take certain actions each turn.
While the robot traverses the board it can interact with other objects on the board such as rocks, points, and power up/down. The players
can place rocks in front of their robot to create obstructions for the other player and can gain power up to aid them in gaining points,
but while getting power ups the players should pay attention as they might get a power down which will hamper their progress.
## Coding Phase
Each player will start in the Coding phase where they will create a code to program their robot using the provided coding blocks. the players
will drag the coding blocks to the coding panel and create their code, but the player doesn't have infinite coding ability as the actions the
robot the player is programing has a certain amount of energy and if an action requires more energy than robots energy the program will fail.
Other than the energy limits the players need to keep an eye on the turn timer since when the timer runs out the program in the coding panel
will be submitted.
![](https://github.com/cs130-w21/13/blob/6a457d6a1b24c1c835b8f806680a6eea528710d6/docs/screenshots/board.png)
## Execution Phase
After the "Coding Phase" comes the "Execution Phase". In the "Execution Phase" the players will be able to see movements of robots on the board. 
At the end of the "Execution Phase" the players will be sent back to the "Coding Phase" to program the robots for the
next turn. At the last "Execution Phase" the players will see a game over screen and will be sent back to the main menu.