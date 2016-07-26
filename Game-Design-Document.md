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
Flight Plan is a puzzle and strategy game. Players control bird characters and draw their own pathway for the birds to follow to get back to their nests. There will be obstacles, such as possible collision with other objects, other birds, possibly planes or both, along the way.

#### Gameplay Mechanics

The controls are simple, requiring only one-finger touch. It's best to draw one continuous path to the exit. The birds can fall through any gaps in the line and get stuck. After the player has drawn a path, a camera follows the birds as it moves along that path towards the exit. Players can challenge their friends on social media sites like Facebook or Twitter. Also, players can show their friends the game and ask for help beating a level. 

#### Level Design

The requirements of each level include the bird characters, the bird nest, any obstacles (these vary by level), and the gameplay controls. The controls will be a pencil, reset button, back button, and next button. The pencil is used to draw the path. The reset button will be a trash can icon and it will reset the current level back to the beginning. The back button will be a back arrow and will take players back to the home screen of the game. The next button will be a forward arrow and will take players to the next level. Players can skip the current level and go on to the next one.

[Back to top ^](#)

---

### Technical

#### Scenes

There will be a home screen. There will be a game screen, which will have at least one level. I've decided to have four levels and a bonus level, which will be a variation of an infinite scroller. I'm considering making two modes. The easy mode will be for players looking for  a relaxing distraction. Then the other mode is timed, and this is for those players looking for a challenge.

#### Controls/Input

The movement of the game is controlled with one finger. Players will draw their own paths for the birds to follow. There will also be back and forward arrows, which are hidden until the player reaches the goal-the bird nest. In the first level, the back arrow will take players back to the home screen at the beginning of the game. For all other levels, the back arrow will go back one level. The forward arrow will take players to the next level. 

#### Classes/SKS
* Classes
  * [list classes needed and some basic information about required implementation]
* SKS
  * [list SKS files you will need to create]

[Back to top ^](#)

---

### MVP Milestones

By the end of the first week, the game should be fully responsive. Players should be able to draw a path and see the bird following it. I did not meet the original goals for Week 1. But by Week 2, the MVP was achieved! The back and forward arrows become visible when the goal is reached. The camera follows the bird as it moves along the path the player drew. By Week 3, there are two fully functional levels and two minimally functional levels. Make the controls smoother. The current lines are jerky and not smooth. Make the game pretty and not just functional. By Week 4, get feedback from testers to see what they like and dislike about the game currently. Make adjustments accordingly. By Week 5, the game should be ready for the App Store. There will always be improvements that can be made, but this is the minimum viable product that can be shown. 

#### Week 1

Add the necessary components, such as the bird character and the bird nest. Write the code to move the bird sprite. Make the game respond to the player's touch. Draw a path and make sure that the bird follows it. Get user feedback!
I did not meet my original goals for Week 1. I'm trying to accomplish these goals during the second week. 

#### Week 2

Minimum viable product achieved!! The game detects the player' touch and creates a square. Swiping across the screen then creates lines made of squares. The bird character(s) follow the path created. Made Level 1 more challenging by hiding restart buttons among the clouds; restart buttons now a different color following user feedback. Added a pencil icon as visual tutorial because users said they weren't sure what to do.

#### Week 3

Level 1 and 2 now complete. Added MainScene.sks with button link to the first level. I also have an app icon now instead of a white grid. Level 3 and 4 now functional. By the end of Tuesday, I want the lines drawn to be smooth. Right now, the lines are abrupt, which is jarring. This looks unprofessional. 
I want to make the Level 3 enemies move in a circle for a greater challenge. Originally, I wanted 2 birds and 2 nests. But that might be too hard. I could delete the extra nest or make it some kind of prize or token. For Level 4, I want to make the planes shoot bullets and if they hit the bird, he dies and the game restarts. By weeks end, I would like to at least have started my bonus level, with the parallax background. 

#### Week 4

See how gameplay mechanics can be improved. For instance, is anything confusing about the game or the controls? What needs improving to make the game more fun? It's not just about functionality anymore. Don't forget to get feedback from instructors and fellow students!

#### Week 5

Figure out what ideas are not completely necessary, but would add to the experience of playing the game. Maybe consider adding a pause button, to relieve pressure on the players. Alternatively, consider adding a timer to increase pressure. Perhaps have two separate levels, an easy mode and a timed mode? See if it's possible to have a calendar that remembers how many days in a row the player has returned to the game. Figure out how to offer different daily rewards.

#### Week 6

The MVP of the game should be finished. Submit the game to the App Store! Add any final tweaks that will improve the gameplay or the look and feel of the game before Saturday.

[Back to top ^](#)