# Verilog Maze Game Engine
 By David Bartolin

## High Level Description
The goal was to create a maze game engine that used a randomizer to create a random maze on the FPGA (field programmable gate array), with both a time limit and a score based on how long it takes the player to complete the maze. The engine automatically draws the maze on the screen after starting the game, and using the .mif (memory) file and the outside java code it can create a new maze using the Sidewinder Algorithm. The engine uses the memory file to check for collisions and for drawing the maze to the screen.

## Background Information
The problem is creating a random simulation in Verilog code to push on the FPGA. The random maze generation happens outside of the Verilog code, so the engine was created so that it can easily use the newly created maze .mif file and push that maze to the screen to be simulated. Existing code for the maze generation was found, and with the aid of Chat-GPT the code was converted from Ruby in Java where it was edited to give only an output of 1's and 0's respectively, for the wall and path tiles in the maze (1's being the wall tiles and 0's being the path tiles).

## Design Description
The design used incorporates multiple FSMs (finite state machines) to create the engine for the maze, the top FSM is the maze driver, and the bottom modules are for the VGA output and the timer calculations. The maze design is based on the .mif file, as the entire maze is stored inside. For both movement and collisions, the engine reads from the file for the desired movement, checking for a 1 or 0 to see if the movement is legal, and then either allows legal movement or prohibits illegal movement. A "1" would mean the movement is prohibited, and a "0" would mean the movement is allowed. If the movement is allowed, the red tile (player) is then drawn to the screen based on the x and y position in the memory file as well as a constant to make sure the player is drawn inside of the maze (the middle of the monitor). There is a separate line of states for each instance of potential collisions, (for each direction of movement) and each sequence of states reads from the file to determine if the movement is possible, returning back to the input state (reading from the KEYs on the board) if the collision is successful and moving to the red tile drawing states if the collision fails. There is also states right after the red tile drawing states to create the white tile trail behind the red tile, this is done so that a user can more easily find the red tile and the previous paths they have taken in the maze if they need to refollow their trail. Movement, input from the KEY[3:0], (KEY[3] being down, KEY[2] being left, KEY[1] being right, and KEY[0] being up) allows one direction of movement at a time, if multiple movement keys are pressed at the same time the red tile does not move to prevent unintentional movements.


To make the maze appear from top to bottom, as the maze is written to the screen, a simple flip calculation flips the  "cursor" to draw the maze to the screen as it appears in the file (rather than sideways), from top to bottom. The timer modules are instantiated to do the timing calculations separately while still using the same clock (50MHz), and another module to take care of displaying the timer to the HEX (seven segment displays) on the DE1 SoC (FPGA) board.   
  

The maze always has both a key tile (green) and a finish tile (light blue) which is how the player can complete the maze. The key must be picked up in order to finish the maze and the game will not end if it is not collected. This is done by checking state in the larger FSM to see if the key is collected, if it is it stops the game and sends a signal to calculate the score, if it is not then the game continues. Once the game is finished, the score is calculated based on the time remaining, using the equation;  
  
score = (minutes * 11'd520) + ((seconds + 8'd37) * 8'd4) + ((miliseconds / 8'd10));  
//(the " 'd " used in the previous code is the decimal representation of those numbers, and the number before is the number of bits)  


where minutes, seconds, and milliseconds are directly from the timer. The timer also stops the player's movements if the player runs out of time before completing the maze, and will then display the lowest score possible, 158. The initialization states in the top FSM set the used variables to the appropriate values and initially draw the maze onto the screen. These states run through the provided memory file and draw to the screen based on the bits in the file, a 1 draws a yellow wall tile and a 0 draws a blue path tile. After completing the maze, the user can reset the maze by pressing KEY[0] (the upward movement key) or at any time of play by flipping SW[9] (the tenth switch on the board) and pressing KEY[3:0] (all of the movement keys). The reset was implemented in this way to avoid any misdrawing to the screen upon resetting, as the KEY inputs allow the best results for the reset. The SW[9] was added so that if the user presses all of the keys at the same time, the maze does not get unintentionally reset.

## Results
The maze engine creates a maze based on the .mif file and allows the player to move throughout the maze. Below are some examples of mazes generated using the java files and the link is to a video of a solution of one of the mazes. This link provided ([https://www.youtube.com/watch?v=gkKqG8R5kGw](https://www.youtube.com/watch?v=gkKqG8R5kGw)) is a video showing the VGA output on a monitor of the "default" maze (the maze that is pushed in the code originally). The video shows a complete run through of the maze and showing the timer as well as the end displaying score. The design can also allow any 120x120 maze to be pushed to the screen as long as it is represented in the form of the wall and path tiles as 1's and 0's. The Java code provided allows easy generation of new mazes, and also a way to write these mazes to the .mif file to be ran in the engine. The engine allows the player to simulate and play the maze, and the gives a score at the end of the players run. This video, [(https://www.youtube.com/watch?v=wuxvJwfg8wg)](https://www.youtube.com/watch?v=wuxvJwfg8wg), shows more in depth of each of the features of the maze engine. These features include, fully functional collision logic, a key and finish logic, and timer and score calculation logic. Pictures provided below also show some of the generated mazes as well as a completed maze.  

## Pictures
This first image is the first maze generated and tested, this is the maze generation that is shown being completed in the video above. The light green square is the key, it is needed to complete the maze. The light blue square is the end, and it ends the game and calculates the score if it is reached before the timer ends and the player has collected the key.

![This image shows the first maze generated by the engine, it is set as the "default" maze with the red tile being the player, the green being the key, the light blue being the finish, the yellow tiles as the wall and the dark blue tiles as the possible paths.](https://github.com/user-attachments/assets/a439c8a2-0973-475a-a7b9-2e3dc6d08c7e)  

The images below are snapshots of other generated mazes using the Sidewinder Algorithm in the provided java files. The key and finish always appear in the same locations, these spots are safe as they will always be open through the random generation.  


![This image is another maze generated from the java code. It shows the key, player, and finish in the same locations as the other maze, as these spots will always be path tiles in every iteration created (by the java generation program).](https://github.com/user-attachments/assets/03096337-ea03-4003-89ef-03ec5d878c8c)
  
Each maze is complete, which means that it is possible to get to any path tile in the maze from any other path tile. The image below shows the solution, from the start, collecting the key, and to the finish of the maze.  

![This image shows the "default" maze completed, and the path needed to complete it. All the mazes generated by the java program are completable, which means from any point a it is possible to reach any point b.](https://github.com/user-attachments/assets/4f26b3b4-ec17-4b6c-9237-f1b5bb4f33da)

## Conclusion
The Verilog Maze Engine creates a maze from the provided memory file (.mif) and draws the maze to the screen with the VGA controller. The engine then allows user input to move the red tile using the KEYS. Checks are run for each movement, for collisions, the key, and the finish of the maze. Once the game is complete, either by running out of time or by collecting the key and completing the maze a score is calculated based on the remaining time. The game can then either be reset by pressing the Up movement key (finishing the level reset) or by flipping the 10th switch and pressing all of the movement keys at the same time.


## Citations
VGA controller and Driver (http://www.drpeterjamieson.com/teaching.html)

Source code(s) for the Sidewinder Algorithm implemented in the java file   
(https://gist.githubusercontent.com/jamis/761547/raw/8e7623be5c6dc1b0af9dd1e88eee726b42e7824d/sidewinder.rb)  
(https://github.com/jamis/zing/blob/293948d5e1b3571fde902eaf0e14cfbde49161eb/lib/mazes/algorithms/sidewinder.rb#L4)

