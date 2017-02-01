# # The Card #
As a user, I want the fire button to be disabled until all of my ships have been legally placed onto the board/grid, so that I cannot start the game without being ready to do so.
# # The Conversation #
1. The fire button should be disabled/greyed-out/hide via Java
2. Only when all the ships are on the board/grid, will the fire button be available for use and be enabled 
# # The Confirmation #
1. Verify that the button is disabled/greyed-out/hidden each time the webpage is rendered onto the screen. A helper function to placeShip() will recognize that when the page is rendered that its arguments have not been fulfilled in order to enable the button onto the screen. 
2. While placing each ship onto the board/grid, the fire button must be disabled/greyed-out until all the ships have been legally placed. The helper function will only have its arguments fulfilled once the ships have been placed. 
3. To test that the fire button is not functioning we expect the fire button to not place anything on the board until the ships have been placed. 
