# **Users Story 2**
## **The Card**
As a user, I want to fire ammunition, so that I may attack the opposing player’s fleet. 

## **The Conversation**
1. When a user fires it can affect only one tile.
2. The user selects a tile's x,y coordinates with a drop down menu. 
3. Each fire is performed by clicking the fire button. 
4. When the firing player hits an opponent's ship, they will continue until a miss occurs.
5. A fire that hits an opponent's ship is marked on the grid with a red tile.
6. A fire that misses an opponent's ship is marked on the grid with a green tile. 

## **The Confirmation**
All tiles will be fired at to test each of the following responses:
* Only one tile is hit when a user fires the tile. A pass condition is when only the selected coordinates reflect the correct tile during a fire. A fail condition is when a fire is indicated in the incorrect tile selected. 
* The x,y coordinates the user selected with the drop-down menu reflect the correct tile on the grid. A pass condition is when all tiles can be successfully selected upon firing. A fail condition is when a tile cannot be successfully selected after being fired at.
* Verify that the fire button performs an actual firing at the tile after being clicked. A pass condition is when all tiles are fired at after clicking fire. A fail condition is when a tile is not fired at after clicking fire. 
* Upon hitting the opponent's ship, the user will continue firing until a miss occurs. A pass condition is when a tile is hit, the user is allowed to perform another fire. A fail condition is when a user is not allowed to perform another fire after hitting a ship. 
*  To test that the tile becomes red to signify hitting an opponent’s ship. A pass condition is when all tiles indicate red after hitting an opponent’s ship. A fail condition is when a marker is not red, but an opponent’s ship is occupying the tile. 
*  To test that the tile becomes green to signify missing an opponent’s ship. A pass condition is when all tiles indicate green after missing an opponent’s ship. A fail condition is when a marker is not green, but an opponent’s ship is not occupying the tile. 

