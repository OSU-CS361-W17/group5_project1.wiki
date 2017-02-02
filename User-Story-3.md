# The Card:
	As a user, I would like to place my ships, so I can be ready to play the game.
	
# The Conversation:
1) Write a function to process place calls from the front end. The function will take in a request object, that contains coordinate and ship type information. The coordinate information will be sent to helper functions described in conversations 2 and 3. If helper functions return positive values the ship coordinates will be stored in the game state object and returned to the front end. if either helper function returns negative, an error message is thrown and the game state is returned unaltered.

2) Write a function to check all existing ship placements, and return whether or not the current placement is valid. The function takes in coordinates, orientation and length, and the game state object. 

3) Write a function to check currently requested ship placement coordinates are within the bounds of the game board. The function takes in coordinates, ornamentation, length. The game state is not needed as the game board size is static.
	
# The Confirmation:
1) Verify a ship can be placed. Test: Place a ship on the board. This will confirm that a ship can be placed on the board. The test will fail if the ship does not place.

2) Verify all ships can be placed. Test: Place all ships on the board. This will confirm that all ship types can be placed, that the game is ready to be played and that the place function works for every ship. The test will fail if a certain ship type doesn’t place on the board.

3) Verify no overlap of ships. Test: Place two ships so that they overlap each other. This will confirm that no ships can be placed so that they are sharing grid locations. The test will fail if the two ships are allowed to share grid locations.

4) Verify ship placement is in bounds. Test: Place a ship out of bounds. This will confirm that ships cannot be placed outside of the game board. The test will fail if the user is allowed to place a ship fully or partially out of bounds.

5) Verify all bounds function properly, meaning all edges recognized so that pieces cannot be placed outside of bounds. Test: Repeat confirmation 4 with all tiles that would allow an out of bounds placement. This will confirm that the out of bounds prevention part of the code is functioning properly at all times. The test will fail if an illegal placement is allowed at any time.