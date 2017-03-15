## Hunter
Card: As a player I want the computer to be better at seeking out my ships so that the game is more challenging

Conversation:
* Give computer the ability to seek out the rest of a ship once it gets a hit
* Computer will behave as it already does until it gets a hit at which point it will fire 3 shots in all   directions in attempt to sink the ship it found
     
Confirmation:
* Fire randomly until you hit something
* Fire 4 more shots in each direction or until you get 4 more hits
* Resume shooting randomly and repeat

## Ethan

Card: As a player, I want to be able to place ships on the board by clicking on a specific location (rather than using row/column dropdowns) so that the game is easier to setup.

Conversation:
   - Only have ship selection and orientation drop downs
   - Ship placement is previewed on the board upon mouse hover
   - Don't preview if the placement is invalid or overlapping
   - Possibly increment ship type index after each placement to speed up things

Confirmation:

   - When hovering, make sure a ship preview is not displayed when over lapping (test all combination of vertical/horizontal ships)
   - Ship preview should go away after placement

## Will
Card: As a player, I want to be able to click on the board to fire or scan so that the game is easier to play.

Conversation:
   - Allow player to highlight a location on the enemy board by clicking on it
   - Player then chooses whether or not to shoot or scan at the selected location

Confirmation:
   - Check that a position on the board has been selected before firing or scanning
   - Check whether or not there has been a collision and update the corresponding cell according to the result
   - Confirm that the AI fires at the player's board each time the player fires or scans

## Francisco
Card: As a player I want computer ship locations to be randomized so that the game is harder.

Conversation:
   - allow the computer ships to be randomized similar to how the players ships are.
   - don't allow for invalid ship placements like overlapping and out of the board placement
 
Conformation:
   - all ships are placed within the board
   - there are only 15 coordinates occupied in the board.
   - a different set of ship locations is given on each randomization 