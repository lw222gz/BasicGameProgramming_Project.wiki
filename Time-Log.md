# Time log:

10/12 - Started to do some documentation, wrote the project vision and some of my requirements. Not done with the requirements yet but I just really wanted to get coding abit. I started off to work with the platforms and I made it so that each platform in the model is just one big platform but in the view it gets seprated and drawn as several just so that I dont stretch a platform image out for an entire level or something like that. 14:50 - 17:30 (2h 40min)

11/12 - Started to work on the player and can now move around and jump. The player is also affected by a gravity effect constantly. The camera also follow the player in X-led. 14:00-16:00, 17:10 - 19:50 (Total: 4h 40min)

14/12 - Drew the images for the player and the platforms. 
Implemented the enemy script, they cant detect a player within the detection area but the player cant die yet. Also restructed my View a bit. Now all view classes inherit from a MainView that contains protected fields for the spritebatch, camera class and content manager. All current implementation has been tested successfully. 13:00-14:00, 14:30 - 19:00 (Total: 5 ½h)

15/12 - Painted the images for the enemy and the enemy detection and implemented them. 12:30 - 17:00 (Total: 4½h)

17/12 - Drew the game background and did a small visual fix for the detection area. I also added some new visual requirements to the requirement list. The contents of that list are visual effects I would consider really cool having in the game.
Finally I also started to work on the menus for the game, starting with the restart menu but Im building it dynamicly so all I need to do is set an enum status to what diffrent kind of menu I want to display. 14:00 - 15:00, 16:30 -19:40 (Total: 4h 10min)

18/12 - Had to refactor my menu code today because I realised a bugg with the way I built it yester day. Dident take long tho. I also have made it so that the player can restart the current level after dying but the button is abit buggy atm for a reason I do not yet know. 12:30 - 15:00 (Total: 2½h)

22/12 - So today I got the path to the next level work tho if the player enters the path to the next level on the last level the game crashes. I was thinking of starting on this but I took a good hard look on my code when I created a new level, here is the old code for creating a small level:
`levelPlatforms.Add(new Platform(new Vector2(0f, 0.95f), 4)); // 0 - 2`

`levelPlatforms.Add(new Platform(new Vector2(0.7f, 0.5f), 2)); // 0.7 - 1.7`

`levelPlatforms.Add(new Platform(new Vector2(0.3f, 0.05f), 3)); // 0.3 - 1.8`

`enemies.Add(new Enemy(new Vector2(1.25f, levelPlatforms[1].StartPosition.Y), Direction.Left));`

this was the code for 3 platforms and 1 enemy. This was basicly 1 screen while I want a level to be around 5-10 screen widths long. So about 5 - 10 times more code for 1 level wich would not only be a hassel to write, but also to after edit and fine tune positions. I noticed this when I was building the first level and it was just too ugly code. So I spent most of the session today to make it so that I can create a level with an array grid as some of my friends at school have showed me an exaple of, so now the code to create one level is:
`levelMakerGrid.Add(new char[,] {
                                {'~','~','~','~','~','~','~','~','~','-','~','~','~','~','~','~','~','~','~','~'},
                                {'~','~','~','~','~','~','~','~','-','~','-','~','~','~','~','~','~','~','~','*'},
                                {'~','~','~','~','~','~','~','-','~','~','~','-','~','~','~','~','~','~','~','~'},
                                {'~','~','~','~','~','~','-','~','~','~','~','~','-','~','~','~','~','~','~','~'},
                                {'~','~','~','~','~','-','~','~','~','~','~','~','~','-','~','~','~','~','~','~'},
                                {'~','~','~','~','-','~','~','~','~','~','~','~','~','~','-','~','~','~','~','~'},
                                {'~','~','~','-','~','~','~','~','~','~','~','~','~','~','~','-','~','~','~','~'},
                                {'~','~','-','~','~','~','~','~','~','~','~','~','~','~','~','~','-','~','~','~'},
                                {'~','-','~','~','~','~','~','~','~','~','~','~','~','~','~','~','~','-','~','-'},
                                {'-','~','~','~','~','~','~','~','~','~','~','~','~','~','~','~','~','~','-','~'}
                            });`

this level is still not too long and it only has platforms on it (the '-' signs) but it is SO much easier to edit levels and create them. There were some wierd ass buggs that I have commented about in the code, basicly when i tried to transform a float with value 0.7 times 10 and parse it to int. -> (int)(myFloat * 10f) would get the value 6 for some reason. I made a work around but that was the main problem that occured today. Also I fixed the button bugg that I reported a couple of days ago. (17:30-00:30, total: 7h) 

25 / 12 - Today I fixed some small buggs with the level creating system I had missed, it was just 2 small things, 1 was that I had written one formula wrong but it was easily spotted and the other was that the level exits spawned wrong. Also gave the player an attack with the keybind V, the attack is going in whatever direction the player last moved and of course this attack can kill an enemy. I also moved all the collision code into it's own class that inherits from the Player class since all collision methods atm use values from the Player class. Also made the game "win-able", the last level is a level that will display a winscreen as a background. Thing is tho that the level actually has a path to the next level but it's unreachable by the player. This is something I want to improve later on. 12:50-13:50, 14:20-17:20 (Total: 4h)

26/12 - Today there was quite alot of work done. The jump is now responsive depending on how long the player holds down space bar, they enemies can patrol, added the main menu with some new buttons, on the main menu the player can choose if they want to play the "real" level or a tutorial level with text descriptions of how to play the game. My little brother also felt like doing some graphics so he made the new platform images. Tomorrow I will try to finish the gun animations for the enemies mainly, thereafter see what I feel like doing.
14:50-17:20 18:00-22:20 (total: 6h 50min)


27/12 - Today I sat A LOT with the particle effect for the enemy gun. I kept changing it 3 times because I realised another way of how I could do it. But in the end I got veary happy with it, I made a folder named VisualEffects where I plan to place all scripts that display any special effect that would only be renderd on a certain event. More things that could be placed in that folder could be enemyDestroyed explosion or the blood particles that I want to have comming out from the player if they get hit by an enemy. I also started to work on the second level and I realised that I have not really reported any tests on how I test the levels them self, which I actually spend a lot of time on. Some jump are really hard or have a trick to them so I spend alot of time testing to make sure that they are all possible and that no shortcuts are avalibel by doing long jumps or something like that. Lastly I started to theory craft on how I want to do the camera functioning and how I should place them out on my level grid since each camera needs to be connected to a power station that I also want to be abel to place out where ever. I got some ideas around it but it doesn't feel like I can find a simpel solution. 17:15-22:00, 23:00 - 01:15 (7h)

29/12 - Today I made the application ready for the first release and published the link to it on the course forums. Also added some background music and sound effects to the enemy guns, enemy dies and if the player dies by falling. The main menu also have a Credit option where it will display proper credits for the content that I use. 14:30-17:00(total: 2½h)

4/1 - Haven't been able to do some updates latly because I'm on a skiing trip with fam and I dont always have avalabilty to Wi-fi. And since im short on internet connection the pushes become big and it's hard to document what I've been doing.  
I've fixed cameras, moving platforms and refactored code here and there to keep it more constant and simple. (Time has also been harder to keep an eye on. But I would guess I've worked around 10h ish)

5/1 - Realised yesterday night that If I would place a power box or enemy on a platform, their position would not be effected by a moving platform. Started to think about a way to do this efficiently but with the way I currently have it built it's abit difficult to include. Will keep thinking about this but while I keep that on hold I created the last level, it's alot bigger than the previous ones, I would say about 2-3 times bigger and I think it is well deserved as this projects last level. (19:00 - 22:00 total: 3h)

7/1 - Went through my TODO notes and started to work on the one with the refactoring of the menu buttons. So I spent some time to and had it work dynamicly so the buttons position would be relevant to when you call the doButton function, when I tested this there was a bugg with the buttons, they would not react properly with a mouse over, I sat about 1½ hours trying to find the bugg when I gave up and just made it back to how it was before. Then I noticed the bugg was still there and I was clue less til I realised it was due to the screen on this laptop is smaller than my game resolution wich caused a bugg with the model coords. So I refactored it AGAIN but now so that you have to send the position for a button in the doButton function. Also cleaned out some comments and look through old code. 12:30 - 17:00

8/1 - Added a new Visual effect so when an enemy dies they cause a small explosion at their location wich has no effect on gameplay what so ever atm. Right now Imma call it done and just clean my code for the assignment presentation.
14:30-15:30