# **Users Story 1**
## **The Card**
As a user, I want to fire ammunition, so that I may attack the opposing player’s fleet. 

## **The Conversation**
1. Write functions that correlate to the user's coordinates selected on the grid. A function will accept the coordinates upon clicking fire, which are then sent to update the game's status. The game's status is then updated and returned to a function.  
2. Write functions that mark grid locations on the board that have been fired at. The function that accepts the coordinates fired 
3. A mark on the grid will be red to indicate that a fire has hit an opponent’s ship
4. A mark on the grid will be white to indicate that a fire missed the opponent’s ship. 

## **The Confirmation**
1. To test that each tile’s coordinates will indicate a fire at the correct location on the grid, each tile will be fired at. A pass situation is that the correlation of each coordinate is correct with each grid location, which will be indicated by a mark in the tile. A fail situation is if any correlation between coordinates and grid location is incorrect. 
2. To test that a mark will appear on the grid indicating it has been fired at, each tile will be fired at. A pass situation is when a mark appears in each tile as it is fired at. A fail situation is if any tile does not have a mark appear after it is fired at.  
3. To test that the red marker is properly signifying hitting an opponent’s ship, each tile will be fired at while a ship is occupying it. A pass condition is when all tiles indicate red after hitting an opponent’s ship. A fail condition is when a marker is not red, but an opponent’s ship is occupying the tile. 
4. To test the proper indication of missing an opponent’s ship in a tile, each tile will be fired at without an opponent’s ship occupying it. A pass condition is when all tiles have a while marker after it has been fired at. A fail condition is when a tile does not have a white marker after firing at it. 