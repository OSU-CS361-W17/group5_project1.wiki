# The Card:
	As a user, I would like to place my ships, so I can be ready to play the game.
	
# The Conversation:
1) Verify no overlap of ships

2) Verify a ship can be placed

3) Verify ship placement is inbounds

4) Verify all ships can be placed

5) Verify all bounds function properly, meaning all edges recognized so that pieces cannot be placed outside of bounds

6) Verify game is ready to play once ships are placed
	
# The Confirmation:
1) Test: Place a ship on the board. This will confirm that a ship can be placed on the board. The test will fail if the ship does not place.

2) Test: Place all ships on the board. This will confirm that all ship types can be placed, that the game is ready to be played and that the place function works for every ship. The test will fail if a certain ship type doesn’t place on the board.

3) Test: Place two ships so that they overlap each other. This will confirm that no ships can be placed so that they are sharing grid locations. The test will fail if the two ships are allowed to share grid locations.

4) Test: Place a ship out of bounds. This will confirm that ships cannot be placed outside of the game board. The test will fail if the user is allowed to place a ship fully or partially out of bounds.

5) Test: Repeat confirmation 4 with all tiles that would allow an out of bounds placement. This will confirm that the out of bounds prevention part of the code is functioning properly at all times. The test will fail if an illegal placement is allowed at anytime. 