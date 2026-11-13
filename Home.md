Welcome to the Murder-Mystery-pygame- wiki!

# Change Log
// Document the changes if any to your requirements, architecture, and/or design. Briefly discuss when those changes were identified and how your team accommodated those changes. //

Arooj originally created a separate pause menu that followed the same format and design as the title screen. However, it was more efficient and straightforward to use the base pause menu that was already programmed by Sean, thus adding the "notebook" section which would serve as the inventory.

Jasmin also added to the pause menu, creating a save and load button to allow for saving a game's progress. She is currently working with Xuno (who is handling UI) to integrate evidence collection into the gameplay.

Xuno tested the demo for the game and made changes to the main menu to allow for easier navigation (i.e., scaling visuals and adding audio). The focus for upcoming sprints will be the UI for features 3 and 5.

Sarah fixed issues regarding character sprites, which were not transparent backgrounds nor facing the right direction when moving.

# Technology Used
// Briefly discuss the technologies that you have used (language, platform, patterns, etc.).// 

We are using Python and the Pygame library to create our game.

# Contributions and Design Decisions
// Describe how the work was distributed for development purposes and mention who implemented each piece and based on which design documents and their source code. If multiple people have worked on one piece, document the % of contribution of each member with respect to that piece. //

Xuno and Arooj outlined the initial storyboards for basic functionality (Sprint 1) using user stories.

Sean then implemented the game loop, as well as the scripts responsible for worldbuilding and navigation.

Arooj worked on the title screen/main menu and pause menu.

Jasmin created the framework for the database that will assist with clue collection.

Sarah created two branches to fix issues regarding the character sprites, which were checked and approved by Jasmin.

Xuno drew the sprites and created two branches for main menu patches and clue collection, respectively. The former's pull request was approved by Arooj.

# Software Reuse
// If you have reused code (methods, classes, components, etc.), provide details of the elements that have been reused and include attributions to the original author(s) [if you followed tutorials, stack overflow posts, etc., include links to those as well]. Also discuss if reuse was beneficial (why/why not). //

I looked up tutorials on how to implement main and pause menus using the Pygame framework; they had also linked a GitHub repository that contained source code for the tutorials. Reusing this was beneficial because it captured all the base components necessary for navigating a main menu and a pause menu within our game. However, I did have to create my own text assets and modify most of the code to make sure that it aligns with the functionality of our game.
Link: https://github.com/russs123/pygame_tutorials/tree/main