# Welcome to the Space Invaders Wiki!

In this wiki, you will discover step-by-step how to create an old-school famous game well known as Space Invaders. I searched a source code of this game in C# .NET and WPF that I could insert easily in an existing program as an "Easter Egg".
But, I have not found any example in WPF I could integrate in my program (only in Windows Forms http://www.c-sharpcorner.com/article/space-invaders-for-C-Sharp-and-net/).
I decided to make my own "Space Invaders" game as I could make it in my childhood with my [Amstrad CPC 6128 on Wikipedia](https://fr.wikipedia.org/wiki/Amstrad_CPC_6128).

## Architecture of the game
To start, the game will be embedded graphically into an UserControl (WPF). It will be easily integrated into an existing application. In addition, I don't want an integration by DLL. All the classes of the game will be contained into a dedicated folder which it will be enough to add to the existing program. A new control of the game will be available to be integrated into your application.

In the UserControl named GameControl, there is:
* an object m_game representing the intelligence of the game independent of the graphical layer WPF,
* a timer m_timerGame clocking the evolution of the game and movements of sprites.
* a variable recording the keyboard keys pressed by the player.

Each timer tick will represent an unit of elapsed time into the game. All the animated sprites will move proportionally with this unit of time. Then, by each tick, it will be necessary to recalculate the new locations of all the graphical objects and redraw all the scene of the game.

The object m_game is an instance of the class Game which will offer the required functions for UserControl:
* Draw(): This function will be called at each tick timer to draw the entire scene of the game.
* Exit(): This function will be called when the player will quit the game.

The class Game allows to draw the environment of the game (score, hi-score, lives, etc.) and to execute the function Draw() which draws the game contents localized into the class Level.

## How to draw a sprite