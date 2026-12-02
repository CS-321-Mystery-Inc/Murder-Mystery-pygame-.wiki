# Change log
Document the changes if any to your requirements, architecture, and/or design. Briefly discuss when those changes were identified and how your team accommodated those changes.

- Initially created another file for level 2. Rolled back to one gameplay file and implemented level 2 instead. Referencing another file when the initial one already included main menu functionality and selected number of players was difficult to do.
- Moved opening notebook from pause menu to in-game instead.

# Technology used
We are using Pygame, a free open source Python library to create 2D video games.  

# Contributions and Design Decisions
Describe how the work was distributed for development purposes and mention who implemented each piece and based on which design documents and their source code. If multiple people have worked on one piece, document the % of contribution of each member with respect to that piece.

Arooj: Worked on the base functionality of clues being collected. Worked on creating the backgrounds for level 1 and 2. Implemented door spawning when a key is collected. Created title screen. Worked on Endgame wiki.

# Software Reuse
If you have reused code (methods, classes, components, etc.), provide details of the elements that have been reused and include attributions to the original author(s) [if you followed tutorials, stack overflow posts, etc., include links to those as well]. Also discuss if reuse was beneficial (why/why not).

To create and spawn a door, we loosely followed a Youtube tutorial. This was beneficial because we wanted to include a passage way to move to the next level. We thought spawning a door when a key is collected can indicate to players that you move on from the first level. The implementation differs a bit since the video shows the door already present in the level, but we made it so that the door is only visible when the key is collected.

Link to tutorial video: https://youtu.be/l287noFCfvA?si=rw-VT8QaJN7bN3Pg

There were also a lot of methods that were defined in the main gameplay loop file that we reused, but all functions in this file were created by us. We wanted to organize all functionalities so that it'd be easier to call and reuse, like spawning NPCs and clues, loading assets, collecting clues, and updating the database (notebook and saving/loading the game) in each level.

For the title screen, we referenced a repository that showed how to implement both a title screen and a pause menu. We used a website to create the buttons for the title screen. This was beneficial since for some of us, this is our first time working with Pygame. Using references and watching tutorials helped us develop pieces of the game that we wanted to include.

Link to Github: https://github.com/russs123/pygame_tutorials/tree/main

Link to Graphic Website: https://www.textstudio.com

# Agreement minutes with the GTA
We agreed to implement the database portion of our game, the notebook of collected clues (Feature 5). We also needed to include clues on the map and NPCs (Feature 4), making sure that clues are also being collected by player 1. We also agreed to make another level of the game.

# Takeaways from UX design, software design and implementation
Provide details on how UX design refined your product. You must indicate and justify at least three in screenshots of your product.
Additionally, provide two examples where your team identified a problem during design rather than implementation. Include documentation screenshots.

<img width="1431" height="784" alt="Screenshot 2026-12-01 at 3 24 45 PM" src="https://github.com/user-attachments/assets/7cd8087c-977f-4d7e-a01e-600ea991cccb" />

When you collect clues, you can open your notebook, which is basically a database of collected clues in the game. The icon for the notebook is in the bottom-middle of the screen when you're playing. We wanted the notebook/database view to be accessible to players so that they can access everything that they've collected over the game to deduce the mystery. You also have the ability to click through each of the clues on the left-hand side to see them in detail.

Our target audience is supposed to be younger kids, so we wanted to make our menus look as simple as possible so they can navigate around without feeling overwhelmed. We have very minimal buttons in our menus and only included ones that are absolutely necessary.

<img width="817" height="530" alt="Screenshot 2026-12-01 at 3 49 15 PM" src="https://github.com/user-attachments/assets/05d1ba71-bbc9-485b-8f13-b95b3ac2256d" />

This is our title screen which only needed three buttons; new game, options, and quit.

<img width="936" height="304" alt="Screenshot 2026-12-01 at 3 49 22 PM" src="https://github.com/user-attachments/assets/a85d5ace-029f-4c49-9cae-6f220e2d291b" />

This is displayed when a user clicks 'OPTIONS'. This shows the controls for moving in the game.

<img width="813" height="380" alt="Screenshot 2026-12-01 at 3 49 38 PM" src="https://github.com/user-attachments/assets/7b676c56-6d74-4c73-930d-7ae29ddd047c" />

This is displayed after clicking 'NEW GAME'. 

<img width="615" height="334" alt="Screenshot 2026-12-01 at 3 49 50 PM" src="https://github.com/user-attachments/assets/6d4cd861-e7db-4f30-ba59-2631527eb5f9" />

When a player clicks 'ESC' on their keyboard, this pause menu shows up. We wanted to also keep this clean, so we opted the ability to open the notebook be in-game instead of users having to pause the game just to refer back to the notebook of collected clues. We thought it wasn't a great idea to have a reductive way of referring to notes when the players need it. The notebook icon in-game is shown below. 

<img width="1126" height="576" alt="Screenshot 2026-12-01 at 3 49 43 PM" src="https://github.com/user-attachments/assets/ef69e873-1a70-4699-b207-5146756436c4" />

Deciding to make a 2D game instead of 3D was done partly because we wanted to use the Python language as this was a shared skillset amongst the group. Pygame is an established open-source library using Python that allows you to create 2D games, which is why we decided to make use of this framework. We wanted to appeal to a younger audience while following the theme/tone of the game, so we used clean 2D assets and a dark contrast for the colors in the game.

One example where we identified a problem during design was deciding what key bindings belong to a player. Ideally, we wanted player 1 to use WASD and the space bar, and player 2 to use arrows so that we follow the left to right convention. However, we realized that player 2 needs the space bar to dash as the astral form. It would've been inconvenient for player 2 using arrows to traverse while having another hand on the space bar. Player 1 doesn't have special abilities, so it made sense to assign the simple right, left, and up arrows to them. We dropped the left to right pattern for the convenience of each player using one hand on the keyboard.

<img width="361" height="270" alt="Screenshot 2026-12-01 at 4 10 32 PM" src="https://github.com/user-attachments/assets/e7e3eff2-9fe1-4409-aad2-d8b7f8289be5" />
