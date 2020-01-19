# **GUI**
When the GUI activated, a white window will be displayed. There the user can choose how hr want to play the game by clicking the menu bar on "Game Start". The two options are::
<br> **Manual** - where first the user places the fruits on the graph, and After that the game begins. During the game the user chooses each robot where to go, by clicking on a node that is neighbor to the current node the robot is on.
<br> **Automatic** - where the user only runs the game and the robots collect the fruit relatively optimally, according to the algorithm in the GameManager class.

In the GUI, while the game is running you can see at any time: the number of the scenario currently being played, the number of moves, and the number of points collected up to the present time. At the end of the game, a message will be displayed showing the total number of points the robots have collected.

The menu in the graphical interface lets you choose two more options to save the game:
<br> **save to KML** - save the last game played as KML file. you need to play first a game to operate this option. the file to save to must be with '.kml' suffix.
<br> **save as image** - save the current draw as .jpg or .png file.

To run the GUI, you must build a MyGamehGUI object with empty constructor.

![GUI](GUI.png)