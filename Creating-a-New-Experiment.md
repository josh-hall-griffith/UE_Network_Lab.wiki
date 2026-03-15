# Creating a New Experiment

To ensure your level integrates seamlessly with The Control Lab ecosystem, follow this standardised process to set up a new experiment.

## 1. Duplicate the Template
![EControlLab_ExperimentState](media/EControlLab.png)  
All experiments must originate from the provided template to ensure core networking and lobby systems function correctly.

* Navigate to `Content/Experiments/Template_Game`.
* Create a new directory for your experiment.
* Group-select the template assets and drag them into your new folder, selecting **Copy Here**.

## 2. Rename and Organise Assets
Maintain project consistency by renaming your assets using your experiment prefix (e.g., `MyMinigame`).

* `Template_Game_Map` → `MyMinigame_Map`
* `Template_Game_Data` → `MyMinigame_Data`
* `template_game_thubnail` → `MyMinigame_Thumbnail`



## 3. Configure Custom Classes
To modify specific rules, player characters, or game states, you must duplicate and rename the core logic classes:

* `BP_Template_Game_GameState` → `BP_MyMinigame_GameState`
* `BP_Template_Game_PlayerController` → `BP_MyMinigame_PlayerController`
* `BP_Template_Game_ThirdPersonCharacter` → `BP_MyMinigame_ThirdPersonCharacter`

## 4. Experiment Data
Open your duplicated Data Asset (`PDA_ExperimentDef`) and complete the details panel:

* **Experiment Name:** The display name shown in the server browser.
* **Student Author:** Your name or group ID.
* **Level File:** Link your specific `_Map` asset.
* **Thumbnail:** Link your `_Thumbnail` texture.
* **Experiment ID:** Assign a unique integer (consult your instructor for the current range).

## 5. Map World Settings
![WorldSettings](media/WorldSettings.png)
After duplicating the template map, you must configure the world to use your custom classes. Open **World Settings** and ensure the **GameMode Override** is set to a GameMode class that uses your new character and state classes.



### GameMode Settings
![GameMode](media/GameMode.png)
When using a new custom game mode, ensure you select custom settings for:
* Game State Class
* Player Controller Class
* Player State Class
* Default Pawn Class

This configuration allows you to override inherited classes for unique game behaviour while keeping the base networking systems intact.