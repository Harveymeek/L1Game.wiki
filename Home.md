What is the game:
Stellar, is an endless runner type game where you are in a space ship trying to maneuver around asteroids flying towards you on a horizontal axis.

How do you win / loose:
the objective is not to win but accumulate points after enemies hit the back edge of the screen and try to achieve a higher score by surviving longer and you lose by hitting an asteroid(enemy) which resets your score after being hit three times.

Note: score changed to increase after enemies hit the edge instead of originally, after each second passing as it was easier to implement.
Note: changed to give player three lives instead of one, as it would make the game more fair.

What keys are used to play:
the up, down, left and right arrow keys are required to move your character up, down, left and right.

what vars , constants and functions are needed:
player
enemies
playerXpos = 
playerYpos = 
playerYspeed = number
playerXspeed = number
PLAYER_SIZE = number
enemyYpos = 
enemyXpos = 
enemyXspeed = number
ENEMY_SIZE = number

gameRun = true // this is for running game and game over

functions:
keyPressed: for when keys are pressed
keyReleased: for when a certain key is released
PlayerMove: while the keyPressed function runs, the player will move across the canvas
keyPressed:

 - add details to the functions

eg var playerXpos = num