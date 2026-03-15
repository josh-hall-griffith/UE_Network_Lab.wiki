# Technical Standards

To ensure every experiment integrates seamlessly with The Control Lab ecosystem and maintains high performance, all level contributions must adhere to the following standards.

## 1. The 60-Second Loop
Every experiment must resolve to a **Pass/Fail** state within 60 seconds. This ensures the shared laboratory ecosystem remains fast-paced and prevents individual experiments from stalling the lobby rotation.

## 2. Visual Style & Performance
To keep project size small and performance consistent across different hardware, stick to these visual constraints:
* **Style:** Use a strict "Testing Facility" aesthetic.
* **Geometry:** Stick to simple, clean geometric shapes.
* **Materials:** Only use the provided `Lab White` and `Hazard Orange` materials.



## 3. Naming Conventions
Follow industry-standard **PascalCase** for all assets to ensure clear organisation and ease of identification for other students.
* **Examples:**
    * `BP_Experiment_CharacterName`
    * `M_Lab_Floor`
    * `T_Lab_HazardStripe_01`

## 4. Input Schema
All experiments must map their controls to the standardised schema below. This ensures players can transition between experiments without needing to re-learn the control layout.

| Action | Key (KB/M) | Controller |
| :--- | :--- | :--- |
| **Move** | WASD | Left Stick |
| **Look/Rotate** | Mouse | Right Stick |
| **Menu Move** | Arrow Keys | D-Pad |
| **Action A: Activate** | E | Left Face Button |
| **Action B: Dash/Cancel** | Shift | Right Face Button |
| **Action C: Jump/Select** | Space | Bottom Face Button |
| **Action D: Special** | Mouse 0 | Top Face Button |
| **Action E: Pause** | Esc | Start/Menu |

## 5. Folder Structure
To prevent asset conflicts, keep your experiments isolated:
* All experiment-specific files must reside within `Content/Experiments/MyMinigame/`.
* Do not move or rename files in the `Content/Core/` directory, as these are required for session management and lobby synchronisation.