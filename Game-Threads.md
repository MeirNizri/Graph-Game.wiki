In this project we used during the game in another two more threads:

<br> The first **GameMoveThread** - operate "move" on the the game every tenth of a second. If the graph is activated automatically, a gameManager object is built. After every operation of move, the gameManager update the fruit location and the robots path. In addition, all information about the game is stored in a String variable in the form of KML. At the end of the game this variable is sent back to the GUI.

<br> The second **GameDrawThread** - updates the drawing of the game on the GUI every tenth of a second.