# Core Classes

The Control Lab framework relies on a set of base classes to handle networking, state management, and player interaction. When creating a new experiment, you will need to duplicate and override these classes to customise your gameplay while maintaining compatibility with the core laboratory systems.



## Base Classes

These classes are located in the `Content/Core` directory and serve as the foundation for every experiment.

### 1. GameState (`BP_Template_Game_GameState`)
The `GameState` is the authoritative source for the current state of the experiment. It is responsible for replicating key variables to all clients.

* **remainingTime (float):** The server-side clock. This uses `RepNotify` (`OnRep_RemainingTime`) to ensure that all clients' HUD timers are synchronised with the server's time.
* **experimentState (EControlLab_ExperimentState):** Tracks whether the game is in `MainMenu`, `GameLobby`, `GamePlaying`, or `GameOver`. 
* **winnerID (int):** Stores the identifier of the winning player or team. Defaults to `0` (no winner).

### 2. PlayerController (`BP_Template_Game_PlayerController`)
The `PlayerController` manages input, HUD visibility, and communication between the player and the server.

* **Responsibility:** Since the controller exists on both the server and the owning client, it is the primary bridge for sending input actions (like "Activate" or "Jump") to the server.
* **Customisation:** When creating a new experiment, you should override this to add experiment-specific input handling.

### 3. ThirdPersonCharacter (`BP_Template_Game_ThirdPersonCharacter`)
The base pawn for all players within the lab. 

* **Replication:** Character movement is handled by the `CharacterMovementComponent`, which is set up to replicate out-of-the-box. 
* **Guidelines:** Ensure your custom character inherits from this base class to utilise the standard input schema and movement replication settings.



## Best Practices
* **Don't Modify Core:** Avoid changing the logic inside the `Core` folder directly. Always use the template-duplication method to ensure your experiment doesn't break other minigames.
* **Replication:** Always verify that your custom variables in a new `PlayerState` or `GameState` have replication enabled if they need to be accessed by other clients.
* **Clean Up:** Use the `GameState` to manage transition logic. If the server triggers a state change, the `GameState` should handle the cleanup or reset of your experiment-specific actors.