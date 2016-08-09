Welcome to the Flight-Plan wiki!

## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
Flight Plan is a puzzle and strategy game. Players draw paths to control the flight of birds on their way back to their nests. There will be various obstacles, such as avoiding collision with other objects, like birds or planes or possibly both, along the way across multiple levels. 

#### Gameplay Mechanics

The controls are simple, requiring only one-finger touch. It's best to draw one continuous path to the exit. Any red objects should be avoided, as these will restart the game. Players can challenge their friends on social media sites like Facebook or Twitter. Also, players can show their friends the game and ask for help beating a level. 

#### Level Design

The requirements of each level include the bird characters, the bird nest, any obstacles (these vary by level), and the gameplay controls. The controls will be a back arrow and next arrow. The back arrow will players back to the previous level of the game. The next button will be a forward arrow and will take players to the next level. In the last level, there will be a home button instead of a next arrow. The arrows only appear when the player has guided to the bird to the goal i.e. the nest. Also, when the objective is achieved a trumpet fanfare sound will be played and a rainbow will appear. This holds true across all seven levels. 

[Back to top ^](#)

---

### Technical

#### Scenes

There will be a home screen. There will be a game screen, which will be level one. There are seven levels total thus far. In addition, there is a settings, info, and a level selector screen. The settings screen has volume on and off buttons. The info screen is for giving attribution for icons used in the game. The level selector screen allows players to go directly to their desired level. 

#### Controls/Input

The movement of the game is controlled with one finger. Players will draw their own paths for the birds to follow. There will also be back and forward arrows, which are hidden until the player reaches the goal-the bird nest. In the first level, there is a home button which will take players back to the main screen of the game. For all other levels, the back arrow will go to the previous level. The forward arrow will take players to the next level. In the last level, there will be a home button instead of a next arrow. 

#### Classes/SKS
* Classes
  * [list classes needed and some basic information about required implementation]
* SKS
  * MainScene.sks, Level.sks, Info.sks, Settings.sks, Tutorial.sks, GameScene.sks, SeedActions.sks, Two.sks, Three.sks, Four.sks, Five.sks, Six.sks, and Seven.sks. 

[Back to top ^](#)

---

### MVP Milestones

By the end of the first week, the game should be fully responsive. Players should be able to draw a path and see the bird following it. I did not meet the original goals for Week 1. But by Week 2, the MVP was achieved! The back and forward arrows become visible when the goal is reached. By Week 3, there are two fully functional levels and two minimally functional levels. Make the controls smoother. The lines consist of squares, which makes the movements jerky and not smooth. Make the game pretty and not just functional. By Week 4, get feedback from testers to see what they like and dislike about the game currently. Make adjustments accordingly. By Week 5, the game should be ready for the App Store. There will always be improvements that can be made, but this is the minimum viable product that can be shown. 

#### Week 1

Add the necessary components, such as the bird character and the bird nest. Write the code to move the bird sprite. Make the game respond to the player's touch. Draw a path and make sure that the bird follows it. Get user feedback!
I did not meet my original goals for Week 1. I'm trying to accomplish these goals during the second week. 

#### Week 2

Minimum viable product achieved!! The game detects the player' touch and creates a square. Swiping across the screen then creates lines made of squares. The bird character(s) follow the path created. Made Level 1 more challenging by hiding restart buttons among the clouds; restart buttons now a different color following user feedback. Added a visual tutorial with some text because users said they weren't sure what to do.

#### Week 3

Level 1 and 2 now complete. Added MainScene.sks with button link to the first level. I also have an app icon now instead of a white grid. Level 3 and 4 now functional. By the end of Tuesday, I want the lines drawn to be smooth. Right now, the lines are abrupt, which is jarring. This looks unprofessional. With Evan's help and a lot of complicated math, the lines now look like nice smooth lines and not just squares.
I want to make the Level 3 enemy birds move in a circular path for a greater challenge. The enemy birds now move forwards and backwards around an invisible sprite node. The birds will restart the game if touched. For Level 4, I added red snowflakes and raindrops. The raindrops are simply there to look pretty and don't actually do anything. The red snowflakes will restart the game if touched, however.

#### Week 4

See how gameplay mechanics can be improved. For instance, is anything confusing about the game or the controls? What needs improving to make the game more fun? It's not just about functionality anymore. Don't forget to get feedback from instructors and fellow students!

#### Week 5

I scrapped my plans for a bonus level with a scrolling parallax background. Instead, I added 3 more levels. Each has a different challenge that must be completed to pass the level.  

#### Week 6

The MVP of the game should be finished. Submit the game to the App Store! Add any final tweaks that will improve the gameplay or the look and feel of the game before Saturday.

[Back to top ^](#)