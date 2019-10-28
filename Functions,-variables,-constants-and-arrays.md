# Variables
         //player variables
         playerXpos = 0;
         playerYpos = 0;
         playerYSpeed = 7;
         playerXSpeed = 0;
         yGravity = 5;
         startingPos = true;
         jumping = false;
        
         //key variables 
         upArrowPressed = false;
         spacebarPressed = false;

         //game variables
         score = 1;
         name = prompt("What is your name?");
         difficulty = prompt("What difficulty do you want to play at?");
         gamePauseBackground = 0;
         gameOverBackground = 0;
         gameFinished = false;
         pauseKeyPressed = false;
         singlePress = true;
         pauseChanger = 1;
         oneTimer = true;
         
         //horizon variables
         horizonYpos = canvas.height - 50;
         horizonXpos = 0;
         horizonWidth = 10;
         horizonLength = canvas.width;

         //object variables
         objectCount = 0;
         objectMaxCount = 2;
         objectXpos = canvas.width;
         objectYpos = horizonYpos;
         objectXspeed = 7;
         objectYspeed = 0;
         objectSize = 0;
         runRandom = true;
   
# constants
        PLAYER_SIZE = 50;
        UP_KEY = 38;
        SPACEBAR_KEY = 32;
        PAUSE_KEY = 80;

# functions 
        window.onload
        mainloop
        loadImgAssets
        drawDino
        startPos
        gameSetup
        difficultySpeed
        objectDraw
        objectMove
        objectRandom
        objectCollision
        pauseGame
        horizonDraw(x,y,w,h,c)
        drawText(msg,x,y,f,c)
        drawScore
        keyPressed(evt)
        keyReleased(evt)
        gravity
        playerJump
        colorRect(x, y, w, h, c)

# arrays
       objects = [];
       imgs = {};