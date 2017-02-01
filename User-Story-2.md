# **Users Story 2**
## **The Card**
As a user, I want to fire ammunition, so that I may attack the opposing player’s fleet. 

## **The Conversation**
1. Write a function that accepts the current game state via the JSON and the coordinate information that the user selected via a POST request. The JSON is deserialized to GSON format, game state information is scanned for a ship in the location the user selected, a hit or miss is determined and noted, the game state information is updated and the GSON is serialized back to JSON format, the hit or miss is reported to the user, and a new game state is returned. 

## **The Confirmation**
1. Each tile will be fired at to verify the coordinates selected by the user correlates to the correct location on the grid. A passing situation is when all firings performed occur at the expected tile on the grid. A fail situation is if any correlation between coordinates selected and a grid location is incorrect. 