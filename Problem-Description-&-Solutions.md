# Initial Problem Statement
When first tackling this project there were a handful of goals I was aiming to accomplish. First off was player movement, this was simply giving the player the ability to both jump and crouch. After that, it was to get the blocks moving across the screen and then to have them increment their speed with time. Once I was able to get both of those working I worked on a signal to detect with the player and obstacles in order to indicate a loss. Next, I had wanted a way to cycle from day and night time based on seconds spent on the run. Lastly, it was implementing the randomness of the blocks so that the game was not just a repeating sequence of the same blocks.

## Player Controls
In the project, I had implemented ways for the player to jump and crouch using the onboard buttons and counters to determine the timing of the jumps. Crouching would simply cut the player model in half, therefore, cutting the hitbox in half allowing the player another way to avoid obstacles.

## Day/Night Cycle
I had a finite state machine that contained two playing states, one that was day time and the other night. To switch between the two states I had set up a counter that counted seconds based on the 50 MHz clock and then switched between day and night every 20 seconds.

## Game Speed
Using the same counter I had for the day/night cycle I had the game increase the speed at which the obstacles were moving every 30 seconds. The speed would then reach maximum speed to keep the game playable.

## Score Counter 
I once again used the seconds counter to keep track of the player score and display it using the seven-segment display. By default, the counter kept track of the time on the current run. If the score was higher than the current high score it would then update the value of the high score. The player could then switch between displaying the high score and current score with a switch to toggle between them.

## Random Generation 
I had a 4-bit bus of blocks that I sent to the VGA and a maximum of three blocks could be displayed on the screen at once. Whenever a block moved off of the screen I then had a set of pre-defined parameters for blocks that I stored in a finite state machine. The game would randomly cycle through these with the aid of the clock. So, once the block was back on the screen it would change from its original state and therefore create a pseudo-random sequence of blocks that the player would dodge.
