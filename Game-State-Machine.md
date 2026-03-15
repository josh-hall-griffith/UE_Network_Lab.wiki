# Game State Machine

The Control Lab uses a robust, state-driven architecture to manage the flow of multiplayer sessions. The game state is controlled by the `EControlLab_ExperimentState` enumeration, which dictates the current phase of the experiment and synchronises logic across all connected clients.



## Experiment States

The `experimentState` variable acts as the authoritative driver for the game flow. Changes made on the server are automatically replicated to all clients.
![EControlLab_ExperimentState](media/EControlLab.png)  
| State | Description |
| :--- | :--- |
| **MainMenu** | The initial state for server discovery and session management. |
| **GameLobby** | Players wait for the host. The "Start" button is only visible to the Host and unlocks once 2 or more players have joined. |
| **GamePlaying** | The active experiment loop. Experiments should run their primary logic here. |
| **GamePaused** | The state triggered when the game is paused. |
| **GameOver** | The final state, triggered when the 60-second timer hits zero or a victory condition is met. |

![Game State Variables](media/gameStateVars.png)  
## Base Variables include:  
*   **remainingTime (float):** Stored in the `GameState`. This uses **RepNotify** (`OnRep_RemainingTime`) to ensure every client's `WBP_HUD_TIMER` is synchronised with the server's authoritative clock.
*   **winnerID (int):** Defaulting to `0` (no winner), this is updated on the Server and replicated to all clients to display the victory screen.
*   **experimentState (EControlLab_ExperimentState):** Defaulting to `MainMenu`, this is updated on the Server and replicated to all clients. Bind events to this to trigger GUI Widgets. Or Set this variable to trigger game state change e.g. game over.
*   **Session Cleanup:** If the **Host** exits the session, a custom cleanup event triggers to return all connected clients back to the Main Menu automatically.

## Implementation & Usage

### 1. State Synchronisation
The `experimentState` variable is stored in the `GameState` base class. Because it is replicated, you can bind events to its `OnRep` function to trigger local client logic:
* **UI Widgets:** Show or hide widgets (e.g., Lobby HUD vs. In-Game Timer) based on the current state.
* **Input Control:** Disable or enable player input when entering `GamePaused` or `GameOver` states.

### 2. The 60-Second Loop
Every experiment is required to resolve to a `Pass/Fail` state within 60 seconds.
* **Logic Requirement:** You must implement logic within your experiment to monitor the `remainingTime`.
* **Transition:** When `remainingTime` reaches zero, the server must update the `experimentState` to `GameOver`.

### 3. Session Cleanup
The architecture includes built-in safety for session management. If the Host exits the session prematurely, a custom cleanup event is triggered. This forces all connected clients to transition automatically back to the `MainMenu` state, preventing players from being stranded in an invalid session.

## Best Practices
* **State-Driven Logic:** Always drive gameplay changes through the state machine rather than hard-coded timers or triggers.
* **Binding Events:** Use the `OnRep_ExperimentState` to clean up local resources when transitioning from `GamePlaying` to `GameOver`.
* **Authoritative Changes:** Only the Server should modify the `experimentState`. Clients should treat this variable as read-only and react to its changes.