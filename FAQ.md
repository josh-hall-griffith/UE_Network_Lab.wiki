## ❓ FAQ

### What is the default entry point?
The default starting map is `Content/Core/Maps/MainMenu`. Always begin from this scene to correctly initialise the network session manager.

### How do I host a session?
![Host Server](media/GFS_Host.PNG)
1. Select **Host** from the main menu.
2. Enter a unique **Server Name**.
3. Select your experiment from the list.
4. Click **Start** to initialise.

### Why can't I see any servers?
*   **Patience:** Broadcast discovery can take up to 20-30 seconds.
*   **Manual Join:** On restricted networks (like University Wi-Fi), use the **Manual Join** option with the host's local IP address.

### The game didn't reset after 60 seconds.
Ensure your experiment's logic sets the `EExperimentState` to `GameOver` when the `remainingTime` reaches zero on the Server.

---

## Known Issues
This is an early preview project, so it will come with some outlier bugs and usability issues. If you find a bug or have a recommendation, please follow the "Contributing" section below to make a change or suggestion.
