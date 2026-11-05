# **Sprint 1 Documentation**

## **Challenges Faced**

1. We had to consider the "scope" of navigation (i.e., whether player movement falls under this category). After the mid-sprint meeting with the GTA, we learned that navigation describes how players "navigate" between two options on screen (e.g., having the option to return to the main menu upon pausing the game).

2. To avoid interfering with the game loop, we created a main menu branch to handle menu functionalities.

## **Use Case Diagram**

<img width="328" height="185" alt="Screenshot 2026-11-04 at 3 15 54 PM" src="https://github.com/user-attachments/assets/54301f2b-865f-4e41-84f6-35a04b86dac8" />

## **Revised Use Case Diagram Sprint 1**
<img width="328" height="185" alt="IMG_2423" src="https://github.com/user-attachments/assets/751923fb-3e49-48b7-bd29-e7a903733cc6" />

In our initial use case diagram, we only defined the high-level interpretation of the game's structure, including the program's beginning, setup (which wasn't defined), and player input. The latter grants users the ability to update game objects and quit the game (i.e., end the program). We initially thought to use sockets and have an AI companion system support the multiplayer aspect of the game. Since then, we have opted for two players sharing the same keyboard, with different keys assigned to different players. We have also scrapped the "AI" portion of our game; that requirement is no longer necessary for the scope of our project. Instead, we are considering traditional NPC designs and encouraging collaboration between players, as opposed to using AI for hints. One of the main functionalities of this game is collecting clues, which has not changed since the initial planning phase. In our revised use case diagram, there is greater focus on the sprint's features, specifically their roles in the game and how they are influenced by user stories. In this sprint, we worked on two features: gameplay exploration/navigation and the two player cooperative gameplay. We interpreted navigation as how players can choose between pausing or quitting/saving on the menu screen, rather than their ability to simply navigate the map. The program begins with the player boots up the loading screen. From there, they have the option to either start a new game or load a new one. If choosing the former, they are prompted to select the number of players. During the game, there are a wide range of features to choose from (i.e., pausing the game, opening the options menu, opening the clues notebook, going back to the game, or simply quitting). We defined "gameplay exploration and cooperative gameplay" as the exact controls and movements designed for each level.

Links: https://github.com/CS-321-Mystery-Inc/Murder-Mystery-pygame-/issues/30, https://github.com/CS-321-Mystery-Inc/Murder-Mystery-pygame-/issues/31

## **Implementation Summary**

This section is "where you explain the source code files 
you are using in your MVP implementation. A sentence will suffice, 
and you may ignore any configuration or framework-generated code."

Gameplay Exploration:

Navigation: Implemented menu functionalities (main menu/title screen, pause/options menu).

Two Player Cooperative Gameplay:


