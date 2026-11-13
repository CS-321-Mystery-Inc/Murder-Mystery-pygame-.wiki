Welcome to the Murder-Mystery-pygame- wiki!

# Change Log

// Document the changes if any to your requirements, architecture, and/or design. Briefly discuss when those changes were identified and how your team accommodated those changes. //

Arooj: Originally, I had created a separate pause menu that followed the same format and design as the title screen. However, it was more efficient and straightforward to use the base pause menu that Sean had already coded in. I just added the "notebook" section, which would be serving as the inventory.

Jasmin: I added onto the menu screen, by adding a save and load button to allow for saving a game progress. I am currently working with Xuno (who is handling UI) to integrate evidence collection into the gameplay.

Xuno: After testing out the demo for our game, I made some changes to the main menu, allowing for easier navigation. As mentioned by Jasmin, my focus for the upcoming sprint will be the UI for features 3 and 5.

Sarah: I fixed issues regarding character sprites not having transparent backgrounds as well as not facing the correct direction when moving.

# Technology Used
// Briefly discuss the technologies that you have used (language, platform, patterns, etc.).// 

We are using Python and the Pygame library to create our game.

# Contributions and Design Decisions

// Describe how the work was distributed for development purposes and mention who implemented each piece and based on which design documents and their source code. If multiple people have worked on one piece, document the % of contribution of each member with respect to that piece. //

Arooj contributed to creating the title screen, main menu, and pause menu of the game. Arooj also drew and interpreted the diagrams in Sprint 1. Xuno and Arooj also created storyboards for user stories.

Sarah created two branches to fix issues regarding the character sprites, which were checked and approved by Jasmin.

# Software Reuse
// If you have reused code (methods, classes, components, etc.), provide details of the elements that have been reused and include attributions to the original author(s) [if you followed tutorials, stack overflow posts, etc., include links to those as well]. Also discuss if reuse was beneficial (why/why not). //

For the main menu, I looked up tutorials on how to implement main and pause menus using the Pygame framework, they had also linked a GitHub repository that contained source code for the tutorials. Reusing this was beneficial because it captured all the base components necessary for navigating a main menu and a pause menu within our game. However, I did have to create my own text assets and modify most of the code to make sure that it aligns with the functionality of our game.
Link: https://github.com/russs123/pygame_tutorials/tree/main