# Variables
       //player variables 
         playerXpos 
         playerYpos 
         playerYSpeed 
         playerXSpeed 
         yGravity 
         startingPos = true;
         jumping = false;
        
         //key variables 
         upArrowPressed = false;
         spacebarPressed = false;

         //game variables
         score 
         name = prompt("What is your name?");
         difficulty = prompt("What difficulty do you want to play at?");
         gamePauseBackground 
         gameOverBackground 
         gameFinished = false;
         pauseKeyPressed = false;
         singlePress = true;
         pauseChanger 
         oneTimer = true;
         
         //horizon variables
         horizonYpos 
         horizonXpos 
         horizonWidth 
         horizonLength 

         //object variables
         objectCount 
         objectMaxCount 
         objectXpos
         objectYpos 
         objectXspeed
         objectYspeed 
         objectSize 
         runRandom = true;
   
# constants
        PLAYER_SIZE
        UP_KEY 
        SPACEBAR_KEY
        PAUSE_KEY

# functions 
        window.onload 
        //defines major variables for the game
        mainloop 
        // runs 60 times per second
        // if gameFinished == false then run all functions inside it
        // if pauseGame == false then run all functions inside it 
        // if gameFinished == true then display endgame screen
        // if oneTimer == true then start gameSetup and oneTimer == false
        loadImgAssets 
        // loads all images for the game
        drawDino 
        // draws the image for the dino character 
        drawCacti
        // draws the image for the objects
        startPos
        // sets the players starting positions in game
        gameSetup
        // defines the variables needed to setup the game
        difficultySpeed
        // sets the difficulty speed of the objects based on score && the prompt at start of the game asking difficulty  
        objectDraw
        // forEach loop through objects array and draw using colorRect function       
        objectMove
        // forEach loop through objects array moving changing x pos  
        // if object is out of left edge of canvas then move back to right and move across the screen again  
        objectRandom
        // gets all objects variables 
        // creates object array that holds variables 
        // pushes object into objects array 
        objectCollision
        // detects when player has collided with object and then stops game
        pauseGame
        // allows the user to pause the game by toggling p key
        horizonDraw(x,y,w,h,c)
        // draws horizon line across canvas, gets x,y,w,h,color
        drawText(msg,x,y,f,c)
        // draws text on canvas, gets message,x,y,f,c
        drawScore
        // draws text for score on canvas and sets how fast the player gains score
        keyPressed(evt)
        // when the player has pressed a specific key, this function will change the *keyPressed to true
        keyReleased(evt)
        // same thing as above, but this time when the key is released it will change the corresponding key to false
        gravity
        // acts as the irl physics in the game, when player has jumped it will bring them back to the ground
        playerJump
        // if keypressed == true (eg up_key) Then change playerYpos by playerYspeed 
        colorRect(x, y, w, h, c) 
        // draws rectangle gets x,y,w,h,color  

# arrays
       objects = [];
       imgs = [];