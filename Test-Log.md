List of tests of diffrent requirements and how they were preformed.

14/12 - Tested the detection area for an enemy and it works no matter what direction the enemy is looking. Tested by debugging where I check the collision and had a debugg point that would be reached if they player got detected. The test was successful.

18/12 - Tested a button created by the menu. Tried pressing quick, tried to hold the mouse over the button before it was draw and functions was put in effect. Though I can push down the mouse button over the button to then drag out the mouse from the button and THEN release the mouse click and the button function still runs. It shouldent so the button testing is atm a  fail.
 * **23/12 UPDATE:** Bugg is now fixed, the problem was that I never reseted the OldMouseState


19/12 - Been testing the new function to make patroling enemies, works as intended. Tested all kinds of syntaxes and no bugg was found. I believe it's thanks to the quite strict syntax I made for creating a patrol path.


27/12 - Testing the level jumps. At this date all of the implemented jumps/ obstacles are possible. (Tutorial level, Level 1 and halfway through level 2)

27/12 - Been testing the shooting particle animation for the enemies, I have tried by jumping into the detection area at several diffrent places. No visual bugg found so far.

27/12 - Created the pause menu and it works as intended. Everyobject on the level freezes up, player doesn not get sudden incease in gravity and controls are not possible in this state.

4/1 - Tested the cameras, a power box can be linked to several cameras but a camera cant be linked to several power boxes (Created a new requirement to fix this.)

4/1 - Noticed a bugg where the enemes could not patrol to the edge of the screen, this is now fixed.

4/1 - Tested the moving platforms functions by creating several diffrent platforms with diffrent lenght and diffrent patrol lengths and no collision issues eighter. State: successful.

5/1 - Tested the third level, all of it's obstacles are possible.