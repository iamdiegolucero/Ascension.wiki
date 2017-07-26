Welcome to the Ascension wiki!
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
The goal of this survival-based game is for the player to get as high as they can to escape the monsters that are chasing them from below.


#### Gameplay Mechanics
The player must run left and right to avoid monsters that fall down from the sky and jump up from the ground while jumping to avoid falling down through gaps in the platform.

#### Level Design
There are a bunch of platforms with gaps in them continually scrolling down (similar to ~Super Mario Run~ and ~Doodle Jump~).

[Back to top ^](#)

---

### Technical

#### Scenes
* There is only one scene in the game, the screen in which the game is actually played.

#### Controls/Input
Swipe left to run left, right to run right, up to jump, and tap anywhere on the screen to shoot your gun.

#### Classes/SKS
* Classes
  * A 
* SKS
  * An SKS file for each unique platform.
  * An SKS file for the game scene where the gameplay happens.

[Back to top ^](#)

---

### MVP Milestones
The user properly use the controls, and the platforms scroll down infinitely. The player can jump through the gaps in the platforms, and die if they fall through.

#### Week 1
_planing your game_
* Tuesday: Start drafting
  * ~~Begin prototype in Keynote [*1 hour*]~~
  * ~~Show basic behavior with scrolling platform, jumping, moving left and right, and death. [*1.0 Hours*]~~
  * ~~Setup a properly scaled game scene with primitives and one test platform [*1 hour*]~~
  * ~~Code connect all primitives [*1 Hour*]~~

* Wednesday: Continue coding, have swiping mechanics done
  * ~~Be able to move left and right when swiping in corresponding direction [*2 hours*]~~
  * ~~Have teleporting mechanism working [*45 Minutes*]~
  * ~~Be able to jump up when swiping up and double jump when you double swipe [*1 hours*]~~
  * ~~Start scrolling platformers and random platform generation [*1 Hour*]~~
* Thursday: Build platforms and begin making them scroll down
  * ~~Have the platforms properly scroll down and delete when they are below a certain point[*1 hour*]~~
  * ~The player can jump on the platforms, goes down with the platforms and can't infinitely go up [*2 hours*]~
  * ~Start tweaking physics [*1 Hour*]~

* Friday: Begin tweaking
  * ~Tweak physics [4 hours]~



#### Week 2
_finishing a playable build_
* Monday
  * ~Add score (most likely time or possibly number of platforms survived) [4/12 hours]~
  * Implement high scores and a high score table [unfinished]
* Tuesday 
  * Add monsters that can come down from the sky or come up from the ground [1 1/2 hours]
  * ~Create a main menu w/ a play button and intro animation [1 hour]~
* Wednesday
  * Add running and jumping animations [2 hours]
  * Add death animation [1 hour]
  * Add scrolling background [1 hour]
* Thursday
  * Clean up code [1 hour]
   * Add graphics [2 hours]
  * Add shooting mechanic and monsters spawning (The rest of the day)
* Friday
  * Bug fixing and general tweaking [1 hours]
  * Add coins that can randomly spawn on the platform [1 1/2 hour]
  * User feedback and possible beginning of implementation based of off that
#### Week 3
* I would like to ship to the App Store by Tuesday and see what kind of a response I get on the game

* Monday
  * Implementation of last Friday's feedback [4 hours]
* Tuesday
  * Try to get connected to Game Center on my game [2 hours]
  * Begin implementation of unlockable characters mechanic with a slots-mechanic [2 hours]
* Wednesday
  * Finish unlockable characters [1 hour]
  * Create at least 10 more characters (they can all just be reskins of the same animations)[2 1/2 hours] 
* Thursday
  * Add a character select screen that only shows unlocked characters [2 hours]
  * Add a few achievements [rest of the day]
* Friday
  * Bug fixing and general tweaking [2 hours]
  * User feedback and possible beginning of implementation based of off that

#### Week 4
_submitting to the App Store_
* I would like to be in a situation where I can spend all of week 4 polishing and simply making my game better to get ready for demo day

[Back to top ^](#)