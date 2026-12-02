# Change Log (as of December 2, 2026)

Initially, Level 2 was created in a separate game loop file. We returned to the original file (gameloop.py) as it already contained the functionalities for main menu and player selection—two features that were difficult to implement.

# Technology Used

* **Base Code:** Python/Pygame
* **Custom Sprites:** LibreSprite
* [**Outsourced Assets:**](https://github.com/CS-321-Mystery-Inc/Murder-Mystery-pygame-/wiki/References) itch.io, GitHub, YouTube, TextStudio

# Contributions and Design Decisions

**Arooj:**
* Worked on the base functionality for clue collection.
* Created the backgrounds for level 1 and 2.
* Implemented door spawning when a key is collected.
* Made the title screen.
* Worked on the Endgame page (GitHub Wiki).

**Sarah:**
* Implemented the title screen when the game is run and level progression.
* Created the drawer and key assets.
* Fixed character sprite issues facing the wrong way.
* Added the ability to toggle levers more than once.

**Xuno:**
* Drew the protagonist and initial notebook designs.
* Patched edge cases in the main menu.
* Loaded assets for clues and NPCs.
* Created NPC class containing narrative and dialogue (npc.py).
* Worked on the Endgame page (GitHub Wiki).

**Jasmin:**
* Implemented the SQLite database for storing collected evidence and game state.
* Implemented the interactive investigation notebook, including clue selection, detailed descriptions, and collection notifications.
* Integrated save/load functionality into the pause menu and added a save confirmation notification during gameplay.
* Implemented interactive NPC dialogue boxes across both levels using the existing NPC dialogue data.
* Refined lever interaction to prevent repeated activation and added sound effects.

# Software Reuse

To transport the player(s) from level 1 to level 2, we added a key that unlocks a door. We loosely followed a [YouTube tutorial](https://youtu.be/l287noFCfvA) for this; the door is already visible in the video, whereas our implementation hides the door until the key is collected.

Multiple functions in gameloop.py were altered for reuse, but all of them were written by us. We organized them by functionality, which made them easier to call; for example, spawning clues and NPCs, loading assets, collecting clues, and updating the database (notebook and saving/loading the game) in each level.

For the title screen, we referenced a [repository](https://github.com/russs123/pygame_tutorials/tree/main) that implements both a title screen and a pause menu. We also created the button GUI using [TextStudio](https://www.textstudio.com). For some of us, this was our first time working with Pygame; these references helped us develop the design we had in mind.

# Agreement Minutes with the GTA

We agreed to refine the database portion of our game; at the time, it only stored one snapshot of the game that the player can load if needed. Now, it stores clues across both levels, which appear in the player's notebook (Features 3 and 5). Additionally, we needed to implement level 2 and spawn clues (i.e., items and NPCs) across the map (Feature 4).

# Takeaways from UX design, Software Design, and Implementation

<img width="1431" height="784" alt="Screenshot 2026-12-01 at 3 24 45 PM" src="https://github.com/user-attachments/assets/7cd8087c-977f-4d7e-a01e-600ea991cccb" />

Located on the bottom-middle of the screen is a button where the player(s) can open their notebook, a database of clues they've collected thus far. We wanted this view to be accessible for players so that they can access everything they need to deduce the mystery. Clicking the clues on the left-hand side opens a detailed description for each.

Our target audience is children 10 and up; the simplistic layout ensures our menus are easy to navigate.

<img width="817" height="530" alt="Screenshot 2026-12-01 at 3 49 15 PM" src="https://github.com/user-attachments/assets/05d1ba71-bbc9-485b-8f13-b95b3ac2256d" />

This is displayed after opening the game (the title screen). There are three buttons: 'NEW GAME,' 'OPTIONS,' and 'QUIT.'

<img width="936" height="304" alt="Screenshot 2026-12-01 at 3 49 22 PM" src="https://github.com/user-attachments/assets/a85d5ace-029f-4c49-9cae-6f220e2d291b" />

This is displayed after clicking 'OPTIONS' (the movement controls).

<img width="813" height="380" alt="Screenshot 2026-12-01 at 3 49 38 PM" src="https://github.com/user-attachments/assets/7b676c56-6d74-4c73-930d-7ae29ddd047c" />

This is displayed after clicking 'NEW GAME'. 

<img width="615" height="334" alt="Screenshot 2026-12-01 at 3 49 50 PM" src="https://github.com/user-attachments/assets/6d4cd861-e7db-4f30-ba59-2631527eb5f9" />

The pause menu is displayed after clicking 'ESC' (on the keyboard). To keep this page simple, we added the ability to open the notebook during gameplay instead of the pause menu. Given that players would be referring to the notebook often, the pause menu was not an optimal design choice.

<img width="1126" height="576" alt="Screenshot 2026-12-01 at 3 49 43 PM" src="https://github.com/user-attachments/assets/ef69e873-1a70-4699-b207-5146756436c4" />

This is the finalized notebook icon.

Opting for a 2D game instead of 3D for this project was done partly because of our shared Python skillset; Pygame is an established, open-source library tailored to 2D games, allowing us to make use of its framework. Also, 2D assets and color contrast would better appeal to younger audiences while maintaining the game's overall theme and tone.

<img width="361" height="270" alt="Screenshot 2026-12-01 at 4 10 32 PM" src="https://github.com/user-attachments/assets/e7e3eff2-9fe1-4409-aad2-d8b7f8289be5" />

During the design process, we identified a potential problem: the key bindings. Ideally, Player 1 (the corporeal protagonist) would use WASD and the space bar while Player 2 (the astral protagonist) would use the arrow keys, following a left-to-right convention. However, we realized that Player 2 needs the space bar for the their dashing mechanic; it would have been inconvenient for Player 2 to use the arrow keys with one hand and the space bar with the other hand. Furthermore, Player 1 does not have special abilities; it made sense to assign the simple arrow keys to them. Thus, we dropped the left-to-right convention for the convenience of each player having one hand on the keyboard.
