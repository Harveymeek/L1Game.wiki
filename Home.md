What is the game:
Stellar, is an endless runner type game where you are in a space ship(grey square) trying to maneuver around asteroids(green, yellow, red, purple squares) flying towards you on a horizontal axis.

How do you win / loose:
the objective is not to win but accumulate points after enemies hit the back edge of the screen and try to achieve a higher score by surviving longer and you lose by hitting an asteroid(enemy) which resets your score after being hit three times.

Note: score changed to increase after enemies hit the edge instead of originally, after each second passing as it was easier to implement.
Note: changed to give player three lives instead of one, as it would make the game more fair.
Note: changed again to give player one life instead of three as it was found too complicated to code.


Variables  

playerXpos, playerYpos, playerSize(Const) 

playerXspeed, playerYspeed 

 

gameRun = true // this is for running game and game over 

 

Array  

Enemies (hold multiple objects for enemy info) 

 

Object  

enemy 

Enemy variables 

 

enemyXpos,enemyYpos, 

enemySize,enemyXspeed 

,enemyYspeed 

 

Events 

Keydown // runs keyPressed function 

Keyup // runs keyPressed function 

 

Functions  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username with message: 'you died'

 

playerMove 

// if keypressed == true (eg left_key) 

Then change playerXpos by playerXspeed 

// same applies for vertrical movement by playerYpos and player Yspeed changes needed 

 

makeEnemy 

// get all enemy variables 

// create enemy object that holds variables 

// push enemy object into enemies array 

  

drawEnemies 

//forEach loop through enemies array and draw using colorRect function 

 

moveEnemies  

//forEach loop through enemies array moving changing x pos 

// if enemy is out of the left of the canvas then move back to the right and start moving along the left again  

// if touching player then set gameRun to false 

 

 

colorRect 

// draws rectangle gets x,y,w,h, color  