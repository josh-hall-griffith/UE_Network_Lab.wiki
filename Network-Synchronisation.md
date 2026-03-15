# Network Synchronisation

To ensure consistent multiplayer behaviour in The Control Lab, we utilise a server-authoritative architecture. The server acts as the single source of truth, and updates are pushed to clients through variable and function replication.



## Core Concepts

All networked logic in this project must adhere to Unreal Engine's replication framework. Familiarise yourself with these foundational concepts:

* [Replicating Actors](https://dev.epicgames.com/documentation/en-us/unreal-engine/replicating-actors-in-blueprints?application_version=4.27): Understanding how and when actors exist across server and client instances.
* [Replicating Variables](https://dev.epicgames.com/documentation/en-us/unreal-engine/replicating-variables-in-blueprints?application_version=4.27): Essential for syncing state variables like `remainingTime` or `experimentState`.
* [Replicating Functions](https://dev.epicgames.com/documentation/en-us/unreal-engine/replicating-functions-in-blueprints?application_version=4.27): Used for triggering events (RPCs) across the network.

## Implementation Standards

### 1. Replicated Variables & RepNotify
In our `GameState`, variables such as `remainingTime` use `RepNotify`. 
* **Why:** When the server updates the `remainingTime`, the `OnRep_RemainingTime` function is automatically triggered on all connected clients.
* **Usage:** Use this to update your UI (e.g., `WBP_HUD_TIMER`) immediately upon receiving the new value from the server.

### 2. Server-Authoritative Logic
Do not allow clients to dictate game rules. 
* **Rule:** If a game-changing event occurs, perform the logic on the server.
* **State Sync:** After the server processes the logic, update a replicated variable (such as `winnerID` or `experimentState`) to reflect the change, allowing clients to observe the update via `OnRep`.

### 3. Experiment State Flow
The `experimentState` variable serves as the driver for client-side feedback.
* When the server changes the state to `GameOver`, the change replicates to clients.
* Clients bind to the `OnRep_ExperimentState` to trigger local GUI changes, play sound effects, or stop input.

## Networked Example: Character Collides with Goal

This process demonstrates how the server handles authoritative logic and how clients respond via RepNotify:

| Step | Location | Action |
| :--- | :--- | :--- |
| **1** | Server | Character overlaps the Goal actor; server-side collision triggers. |
| **2** | Server | Server sets `winnerID` and updates `experimentState` to `GameOver`. |
| **3** | Network | Variable updates are automatically sent to all connected clients. |
| **4** | Client | `OnRep_ExperimentState` triggers locally on each client. |
| **5** | Client | Clients execute the local event to display the "Victory/Defeat" UI widget. |



## Best Practices
* **Minimise Bandwidth:** Only replicate variables that are essential for gameplay. Do not replicate every tick.
* **Validate on Server:** Always assume client inputs are untrusted. Any input triggering a critical game state change must be validated on the server before applying changes.

---

## Further Reading
For a comprehensive understanding of UE networking and advanced optimisation, please refer to the official documentation:

* [Networking Overview for Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-overview-for-unreal-engine)
* [Performance and Bandwidth Tips for Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/performance-and-bandwidth-tips-for-unreal-engine)