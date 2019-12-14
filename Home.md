Welcome to the BlockRunner wiki!

# Abstract
For this project, I set out to recreate the dino runner game that is built in the Google Chrome browser. The project was built in Verilog HDL using an Altera Cyclone II board with Quartus version 13.0sp1 driving the board. Currently, the game contains the fundamentals of the original but instead of being a dinosaur, the player is a block that is trying to dodge the other oncoming blocks as they speed up over time. 

# Problem Description & Solutions
## Player Controls
In the project, I had implemented ways for the player to jump and crouch using the onboard buttons and counters to determine the timing of the jumps. Crouching would simply cut the player model in half, therefore, cutting the hitbox in half allowing the player another way to avoid obstacles.

## Day/Night Cycle
I had a finite state machine that contained two playing states, one that was day time and the other night. To switch between the two states I had set up a counter that counted seconds based on the 50 MHz clock and then switched between day and night every 20 seconds.

## Game Speed
Using the same counter I had for the day/night cycle I had the game increase the speed at which the obstacles were moving every 30 seconds. The speed would then reach maximum speed to keep the game playable.

## Score Counter 
I once again used the seconds counter to keep track of the player score and display it using the seven-segment display. By default, the counter kept track of the time of the current run and then if the score was higher than the current high score it would then update the value of the high score. The player could then switch between displaying the high score and current score by switching switch 0.

## Random Generation 
I had a 4-bit bus of blocks that I sent to the VGA and a maximum of three blocks could be displayed on the screen at once. Whenever a block moved off of the screen I then had a set of pre-defined parameters for blocks that I stored in a finite state machine which the game would randomly cycle through. So, once the block was back on the screen it would change and therefore create a pseudo-random sequence of blocks that the player would dodge.

# Background Information
## What is the block runner?
The objective is just like that of the Google Chrome dino runner, dodge as many blocks as you can and try to go for as long as you can to achieve a high score! As the game time increases so does the speed of the game so the difficulty increases.
## VGA Module
I used [this article](https://timetoexplore.net/blog/arty-fpga-vga-verilog-01 ) to help decipher how to control the VGA, I only had to change the timing to make it work on the Altera Cyclone II.
## How to use the VGA
It was quite simple on the Cyclone II, I had created wire objects which had x and y constraints of how to draw each of the rectangles. The (0,0) position was in the top left corner of the monitor with positive x going to the right and positive y going to the bottom of the screen. I then assigned each rectangle 4-bit color values that changed depending on which state the game was in. 


## State Descriptions
* __Menu__
  * The menu would wait for player input to start the game and would reset all the counters, clouds, and the day/night cycle.
* __Playing Day__ 
  * This would be the initial state where the player is dodging blocks and initializes all the counters to start running the game.
  * Once twenty seconds passed a toggle would switch and then send the game to the night state.
* __Playing Night__
  * This state was very similar to the day state but instead changed the background, darkened the colors, and displayed stars in the sky. 
* __Lose__
  * When in the lose-state the current score would be compared to the high score and then update the high score if need be.
  * This state was triggered only when a collision was detected displayed "oof" indicating the player has lost.
  * The player could then hit a button to go back to the menu and play another round

# Technical Description


# Known Issues and Future Implementations
So far, the known issues in the game are that sometimes the player can clip through the ground although he will return to his proper position and does not actually break the game. Also on rare instances, there are times the game will come to a complete halt and it needs to be reset. 

Lastly, my biggest hurdle was trying to get the random number generator to work with the linear feedback shift register. I ran into an issue where my register did not return unique enough values to be viable so I decided to make an infinite looping finite-state machine that would select a state containing block parameters depending on the clock and when a block was off the screen.  

## Future Implementations
* Add sprites to player models and cacti for better graphics
* Fixing the speed increase to become more gradual over time
* Getting the random number generator to work with the linear feedback shift register
* Change the jump height depending on how long the button is pressed

# Conclusions 

## Citations
I used the following article in order to assist with configuring the VGA https://timetoexplore.net/blog/arty-fpga-vga-verilog-01 

