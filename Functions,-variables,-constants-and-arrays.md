# Variables
         //player variables
         playerXpos = 0;
         playerYpos = 0;
         playerYSpeed = 7;
         playerXSpeed = 0;
         yGravity = 5;
         startingPos = true;

         //key variables 
         upArrowPressed = false;
         spacebarPressed = false;

         //game variables
         score = 0;
         name = prompt("What is your name?")
         difficulty = prompt("What difficulty do you want to play at?")
         //horizon variables
         horizonYpos = 350;
         horizonXpos = 0;
         horizonWidth = 10;
         horizonLength = 1200;

         //object variables
         objectCount = 0;
         objectMaxCount = 2;
         objectXpos = 1300;
         objectYpos = 0;
         xSpeed = 5;
         objectSize = 0;
         runRandom = true;
         objectArray = [];

# constants
        PLAYER_SIZE = 50;
        UP_KEY = 38;
        SPACEBAR_KEY = 32;

# functions 
        window.onload
        mainloop
        startPos
        drawScore
        objectDraw
        objectMove
        objectRandom
        horizonDraw
        keyPressed(evt)
        keyReleased(evt)
        gravity
        playerJump
        colorRect(x, y, w, h, c)

# arrays
       objectArray = [];