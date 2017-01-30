# As a user, I want the drop-down list of ships to be placed onto the game board/grid dynamic, so that I know what ships can be placed onto the board/grid. 

## The Conversation
1. Have the drop-down initially reflect the user’s inventory of ships in accordance with game rules (specified above)
1. As ships are placed onto the board/grid, the ships are removed from the drop-down list

## The Confirmation
1. As each ship is placed onto the board, verify that that type of ship is no longer in the drop-down list. The number of ships on the board and in the drop-down list should always sum to seven.
1. As each ship is placed onto the board, verify that that ship occupies the correct coordinates & has the correct orientation, based on the user input.
1. Prevent the user from placing ships in such a way that any part of any ship goes over the bounds of the board. A pass condition is the ship being within the bounded coordinates. A fail condition is any part of any ship exceeding the bounds of the grid. 
1. Prevent the user from placing ships in such a way that they overlap. This means that ships can’t cross, or overlap in parallel.
