# **Sprint 1 Documentation**

## **Challenges Faced**

Write any challenges faced while implementing the first sprint features.

While thinking of navigation, we had to think about whether this category already falls into the players moving around on platforms. After speaking to the GTA, navigation can involve how players also have to "navigate" around an options menu or go back to the main menu. We created a main menu branch to handle menu functionalities, just so we don't touch the actual game loop.

## **Use Case Diagram**

<img width="328" height="185" alt="Screenshot 2026-11-04 at 3 15 54 PM" src="https://github.com/user-attachments/assets/54301f2b-865f-4e41-84f6-35a04b86dac8" />

## **Revised Use Case Diagram Sprint 1**
<img width="328" height="185" alt="IMG_2423" src="https://github.com/user-attachments/assets/751923fb-3e49-48b7-bd29-e7a903733cc6" />

In our initial use case diagram, we only defined the high level interpretation of the structure of the game. We included how the program would begin, the setup (which wasn't defined), and the player input would update the game objects and put on the screen. The player input also has the ability to quit the game, making the overall program end. The diagram also included the overall relationship of the game to the clients (players), and the general behavior in which the players would showcase while playing the game. We also initially thought of using sockets and having an AI companion system to support the multiplayer aspect. Since then, we've opted for two players using the same keyboard with different keys assigned to different players. We've also scrapped the "AI" part of our game since that requirement wasn't necessary for the scope of our project, opting for the traditional NPC designs and scrapping the AI companion giving hints, as we want to encourage collaboration within the game if the multiplayer option is enabled. One of the main functionalities of this game is collecting clues, which hasn't changed since the games conception. In our revised use case diagram, this focuses more on the sprint's features, how it impacts user stories, and how they would exactly play the game. In this sprint, we worked on two features: gameplay exploration/navigation and the two player cooperative gameplay. For navigation, we interpreted this as how the player can navigate the game in not just literally navigating how the characters move, but rather how to use the menu screens in case they need to pause the game or just quit and save. In the diagram, the player first starts the program and has the option to either start a new game or load a new one. If selecting a new one, the player can select the number of players and start the game. During the game, the player can pause the game and open the options menu, they can either quit, open the clues notebook, or go back to the game. For gameplay exploration and cooperative gameplay, we defined the exact controls and movements players would be able to do while playing each level in the game.

Links: https://github.com/CS-321-Mystery-Inc/Murder-Mystery-pygame-/issues/30, https://github.com/CS-321-Mystery-Inc/Murder-Mystery-pygame-/issues/31

## **Implementation Summary**

This section is "where you explain the source code files 
you are using in your MVP implementation. A sentence will suffice, 
and you may ignore any configuration or framework-generated code."

Gameplay Exploration:

Navigation: Implemented menu functionalities (main menu/title screen, pause/options menu).

Two Player Cooperative Gameplay:


