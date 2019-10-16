Welcome to the programmingL1 wiki!
I am going to code the popular offline google chrome game, T-Rex jumper or Dino Jump.

Program = T-Rex Game
The idea is to avoid oncoming objects approaching along a horizontal line. It progressively gets harder as the game gets faster. Could add new features to make it more unique.  

How to play:
Avoid objects by jumping and see how long you can last.

How to win:
In the original game it's infinite, you can't win. However I could add levels or getting to a set point in the game to win. 

How to lose:
If you touch the objects you will die, no lives, you will just restart.

Main Functions:
Player Move/Player Jump - movement for the player to be able to avoid the objects and play the game.
Gravity - When player jumps, it makes sure they can't just basically fly, and have to go back to the ground to jump again.
Objects - Objects the player has to avoid, will be randomly generated.

Relevant Implications:

Extra Code:
//                if (object.objectXpos < 0) { //edge bounce
                //                    object.xSpeed = object.xSpeed * -1;
                //                    score++; //adds 1 score everytime the objects bounce
                //                    console.log('score: ' + score);
                //                }

