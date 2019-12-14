# Welcome to the BlockRunner wiki!

For this project, I set out to recreate the dino runner game that is built in the Google Chrome browser. The project was built in Verilog HDL using an Altera Cyclone II board with Quartus version 13.0sp1 driving the board. Currently, the game contains the fundamentals of the original but instead of being a dinosaur, the player is a block that is trying to dodge the other oncoming blocks as they speed up over time. 

# Background Information
## What is the block runner?
The objective is just like that of the Google Chrome dino runner, dodge as many blocks as you can and try to go for as long as you can to achieve a high score! As the game time increases so does the speed of the game, therefore, difficulty increases.
## VGA Module
The VGA was the most fundamental part of my project, as it enabled me to display my game to a monitor. I used [this article](https://timetoexplore.net/blog/arty-fpga-vga-verilog-01 ) to help decipher how to control the VGA, I only had to change the timing to make it work on the Altera Cyclone II.
## How to use the VGA
It was quite simple on the Cyclone II, I had created wire objects which had x and y constraints of how to draw each of the rectangles. The (0,0) position was in the top left corner of the monitor with positive x going to the right and positive y going to the bottom of the screen. I then assigned each rectangle 4-bit color values that changed depending on which state the game was in. 


## State Descriptions
* __Menu__
  * The menu would wait for player input to start the game and would reset all the counters, clouds, and the day/night cycle.
* __Playing Day__ 
  * This is the initial state of playing where the player is dodging blocks and initializes all the counters to start running the game.
  * Once twenty seconds passed a toggle would switch and then send the game to the night state.
* __Playing Night__
  * This state was very similar to the day state but instead changed the background, darkened the colors, and displayed stars in the sky and seamlessly switched the current blocks and player to this state. 
* __Lose__
  * When in the lose-state the current score would be compared to the high score and then update the high score if need be.
  * This state was triggered only when a collision was detected and displayed "oof" indicating the player has lost.
  * The player could then hit a button to go back to the menu and play another round.


# Known Issues and Future Implementations
So far, the known issues in the game are that sometimes the player can clip through the ground, although he will return to his proper position, and does not actually break the game. Also on rare instances, there are times the game will come to a complete halt and it needs to be reset, I was not really sure what was causing this issue but my assumption was a timing issue when going through state changes. 

Lastly, my biggest hurdle was trying to get the random number generator to work with the linear feedback shift register. I ran into an issue where my register did not return unique enough values to be viable so I decided to make an infinite looping finite-state machine that would select a state containing block parameters depending on the clock. This would happen when a block was off the screen and the block would stick to a state when wrapped back on to the screen.  

## Future Implementations
* Add sprites to player models and cacti for better graphics
* Fixing the speed increase to become more gradual over time
* Getting the random number generator to work with the linear feedback shift register
* Change the jump height depending on how long the button is pressed

# Conclusions 
I was pretty happy with how the project turned out, I found that generating randomness was by far the hardest part to implement into the game. Although I was able to implement all of the fundamental features I had wished for. If I had more time there is definitely room to improve upon this project. 

## Citations
I used the following article in order to assist with configuring the VGA https://timetoexplore.net/blog/arty-fpga-vga-verilog-01 

