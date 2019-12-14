# Counters
Most of my game's functionality relied on the use of counters. This includes timings for switching states, speed of blocks, score counters and randomness. 

The most used counter was simply counting up to 50,000,000 to represent one second. This is due to the fact that the cyclone II is running on a 50 MHz clock. I then reset that counter when it reached 50,000,000 and incremented a second counter which represented the seconds passed. This counter was used for the score, state transitions, and cloud movement.

# Randomness
My first attempt at creating randomness was using a linear feedback shift register (LFSR). My main concern with using this was generating a random seed. So my solution was to have another counter that was constantly incrementing on every clock tick and then reset when the register storing the count was maxed out. Then whenever a player had moved it would set the seed count equal to the seed that I was feeding into my LFSR. This would help randomize the sequence that the LFSR was outputting to try to induce more randomness. 

I was then going to send the output from that LFSR to a finite state machine to select the different cases that contained the pre-defined block parameters. Those parameters then went back to my 4-bit block bus that contained my different block types and modified the values of the block's height, width, and y-positions that were off the screen. 

Unfortunately, since the output from my LFSR was not delivering quality outputs, I had to settle with just a constantly cycling finite state machine that I would draw values from whenever a block was off the screen. This did achieve the effect of randomness that I was seeking but in future implementations, I would definitely try to debug the LFSR for a better randomized algorithm. 

# Movement
As previously mentioned above, I used counters to determine when to move blocks. I did so by simply adding or subtracting to a register that was holding the current x-position of either the block or cloud. Likewise, I did the same for the player block but instead, I held the player blocks x-position fixed and just adjusted the y-position for jumping. For crouching, I had adjusted both the player's height value and y-position. All these movements were tweaked by adjusting the counters for when the respective x and y positions were incremented. In the future, I believe that some of these counters could've definitely been adjusted to make things such as the cloud movement and speed increase of the blocks smoother. 
