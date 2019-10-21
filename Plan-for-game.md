Welcome to the programmingL1 wiki!
###  I am going to code the popular offline google chrome game, T-Rex jumper.

Program = T-Rex Game,
the idea is to avoid oncoming objects approaching along a horizontal line by jumping over them. It progressively gets harder as the game and objects get faster. Meaning you have to be more precise with the timing of your jumps and have a good enough reaction time.

How to play:
Avoid oncoming objects by jumping over them and see how long you can last.

How to win:
In the original game it's infinite, you just go until you die. Beating your personal best is the aim of the game. However I could add levels or getting to a set point in the game to win etc. 

How to lose:
If you touch the objects you will die, no lives, you will just have to restart.

Main Functions:
Player Jump - This function acts as the main movement for the player to be able to avoid the objects by enabling the player to jump when they press spacebar or up arrow.
Gravity - The behavioral property for this function is used in most games. Gravity will act as a barrier or limitation to the player. When the player jumps, there should always be an opposing force like in real life, so they can't defy the laws of physics, basically making sure they cannot fly.
Objects - Objects the player has to avoid, will be randomly generated.

Relevant Implications:
Functionality = ensuring that the program functions consistently in all cases without bugs.   
End User Consideration: 
 

Extra Code:

//        function objectRandom() {
        //            var objectSize = Math.floor(Math.random() * (50 - 20) + 20);
        //            var ObjectXpos = Math.floor(Math.random() * (canvas.width - objectSize - 10));
        //            var objectYpos = Math.floor(Math.random() * (canvas.height - objectSize));
        //            var objectXspeed = Math.floor(Math.random() * (15 - 2) + 2);
        //            var objectYspeed = Math.floor(Math.random() * (15 - 2) + 2);
        //
        //            var newBrickObject = {
        //                objectSize: objectSize,
        //                objectXpos: ObjectXpos,
        //                objectYpos: objectYpos,
        //                objectXspeed: objectXspeed,
        //                objectYspeed: objectYspeed
        //            }
        //
        //            return newBrickObject;
        //        }
        //        var objects = [];
        //
        //        function makeObjects() {
        //            const OBJECT_SIZE = 20;
        //            var objectYpos = 0 - OBJECT_SIZE;
        //            var objectYspeed = Math.floor(Math.random() * (12 - 3) + 3);
        //            var objectPosOptions = Math.floor(Math.random() * 3) + 1;
        //            var objectXpos = objectPosOptions * 100;
        //            var objectXspeed
        //
        //            var object = {
        //                objectXpos: objectXpos,
        //                objectYpos: objectYpos,
        //                OBJECT_SIZE: OBJECT_SIZE,
        //                objectXspeed: objectXspeed,
        //                objectYspeed: objectYspeed,
        //                objectColor: 'white',
        //
        //            }
        //            objects.push(object);
        //        }
        //        var totalObjects = 6;
        //
        //        for (i = 0; i < totalObjects; i++) {
        //            makeObjects();
        //        }
        //
        //
        //        function moveObjects() {
        //            object.forEach(function(object, i) {
        //                object.objectYpos += object.objectYspeed;
        //                if (object.objectYpos > canvas.height) {
        //                    object.objectYpos = 0 - object.OBJECT_SIZE;
        //                    object.objectYspeed = Math.floor(Math.random() * (12 - 3) + 3);
        //                    var objectPosOptions = Math.floor(Math.random() * 3) + 1;
        //                    object.objectXpos = objectPosOptions * 100;
        //                }
        //                if (object.objectXpos + object.OBJECT_SIZE > playerXpos && object.objectXpos < playerXpos + playerSize) {
        //                    playerXpos = 0;
        //                }
        //            });
        //        }//end of moveObjects
