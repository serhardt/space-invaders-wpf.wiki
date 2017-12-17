# Welcome to the Space Invaders Wiki!

In this wiki, you will discover step-by-step how to create an old-school famous game well known as Space Invaders. I searched a source code of this game in C# .NET and WPF that I could insert easily in an existing program as an "Easter Egg".
But, I have not found any example in WPF I could integrate in my program (only in Windows Forms http://www.c-sharpcorner.com/article/space-invaders-for-C-Sharp-and-net/).
I decided to make my own "Space Invaders" game as I could make it in my childhood with my [Amstrad CPC 6128 on Wikipedia](https://fr.wikipedia.org/wiki/Amstrad_CPC_6128).

## Let's play to the game!
You are a space ship who must destroy the invading enemy space ships as they descend upon your little 8-bit world.
Use the [SPACE] bar to fire your gun at them and blow each ship to pieces. Be careful though, because these ships fire back and as you deplete their numbers, the space invaders get faster and faster until the last remaining ship appears to move at near warp speed.
To ensure you stay alive as long as possible, hide behind the green walls and develop and a run-and-gun mentality.

![Screenshot #1](https://erhste.files.wordpress.com/2017/12/capture_sig_1.png)

## Programmation of the game
To start, the game will be embedded graphically into an UserControl (WPF). It will be easily integrated into an existing application. In addition, I don't want an integration by DLL. All the classes of the game will be contained into a dedicated folder which it will be enough to add to the existing program. A new control of the game will be available to be integrated into your application.

In the UserControl named GameControl, there is:
* an object m_game representing the intelligence of the game independent of the graphical layer WPF,
* a timer m_timerGame clocking the evolution of the game and movements of sprites.
* a variable recording the keyboard keys pressed by the player.

Each timer tick will represent an unit of elapsed time into the game. All the animated sprites will move proportionally with this unit of time. Then, by each tick, it will be necessary to recalculate the new locations of all the graphical objects and redraw all the scene of the game.

The object m_game is an instance of the class Game which will offer the required functions for UserControl:
* Draw(): This function will be called at each tick timer to draw the entire scene of the game.
* Exit(): This function will be called when the player will quit the game.

The class Game allows to draw the environment of the game (score, hi-score, lives, etc.) and to execute the function Draw() which draws the game contents localized into the class Level. The class Game will contain the static graphical objects used to draw the graphical objects of the game like brushes, pens and patterns. The brushes and the pens are WPF objects. The patterns will be used to draw the graphical objects as sprites in "pixel" mode.

As we saw before, the class Game contains an object Level specifically foreseen to manage the cinematic of the game. This class initializes, installs the game and allows the player to play with the rendered game. 

## How to draw a sprite
To draw sprites, I didn't want use graphical files but generate them line by line from a comma separated string. In addition, I wanted also define several drawings for a same sprite to animate it more easily. With each sprite, a sequence of animation will be associated. And for example, an invader will be animated according to its associated sequence of animation at each tick of the graphical timer.
To draw a sprite with a pixel look and feel, the processor will follow a suit of '0' and '1' separating lines by spaces and drawings by commas. Each character '1' will correspond to a colored pixel and each character '0' to a transparent pixel.