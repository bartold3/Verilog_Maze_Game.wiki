# FGPA Maze Game Engine
 By David Bartolin
## High Level Description
The goal was to create a maze game engine that used a randomizer to create a random maze for the player to complete, with both a time limit and a score based on how long it takes the player to complete the maze. The engine automatically draws the maze on the screen after starting the game, and using the .mif memory file and the outside java code it can create a new maze using the Sidewinder Algorithm. 
## Background Information
The problem is creating a random simulation in Verilog code to push on the FPGA. While the random maze generation still happens outside of the Verilog code, the engine was created so that it can easily use the newly created maze .mif file and push that maze to the screen to be simulated.
## Design Description
The design used incorporates multiple FSMs to create the engine for the maze, the top FSM is the maze driver, and the bottom modules are for the VGA output and the timer calculations. The maze design is based on the .mif file, as the entire maze is stored inside. For both movement and collisions, the engine reads from the file for the desired movement, checking for a 1 or 0 to see if the movement is legal, and then either allows legal movement or prohibits illegal movement. To make the maze appear from top to bottom, as the maze is written to the screen, a simple flip calculation flips the  "cursor" to draw the maze to the screen as it appears in the file, from top to bottom.
## Results
The maze engine creates a maze based on the .mif file and allows the player to move throughout the maze. Below are some examples of mazes generated using the java files and the link is to a video of a solution of one of the mazes.

show results, probably add pictures here too
## Conclusion
summary
## Citations
VGA controller and Driver (http://www.drpeterjamieson.com/teaching.html)

Source code for the Sidewinder Algorithm (https://gist.githubusercontent.com/jamis/761547/raw/8e7623be5c6dc1b0af9dd1e88eee726b42e7824d/sidewinder.rb)

