# The Control Lab: Wiki

Welcome to the official developer documentation for The Control Lab. This wiki contains the technical specifications, architectural references, and best practices for engineering networked experiments within the framework.

---

## 🏗️ Architecture & Systems
Understand the mechanics of the lab to build stable, performant experiments.

* **[Network Synchronization](Network-Synchronization):** A deep dive into the server-authoritative model, `RepNotify` variables, and state management.
* **[Game State Machine](Game-State-Machine):** Overview of the `EControlLab_ExperimentState` and how to handle transitions between Lobby, Playing, and Game Over.
* **[Core Classes](Core-Classes):** Reference documentation for the base `GameState`, `PlayerController`, and `PlayerState` classes.

## 🕹️ Development Workflow
Standardized procedures to ensure your work integrates with the ecosystem.

* **[Creating a New Experiment](Creating-a-New-Experiment):** Comprehensive guide on duplicating the template, asset naming conventions, and `World Settings` configuration.
* **[Technical Standards](Technical-Standards):** Mandatory performance guidelines, including material constraints and folder structures.
* **[Input Schema](Input-Schema):** The standardized mapping for all laboratory experiments to ensure compatibility across all controller types.

## ❓ Troubleshooting & FAQs
* **Session Discovery:** Common pitfalls with server browser initialization.
* **Networking Limits:** Best practices for staying within the 60-second Pass/Fail loop.
* **Plugin Dependencies:** Troubleshooting issues with the `Advanced Sessions` plugin.

---

### Need Help?
* **Contact:** Josh Hall – [joshua.hall@griffith.edu.au](mailto:joshua.hall@griffith.edu.au)
* **GitHub Issues:** [Open a new issue](https://github.com/josh-hall-griffith/UE_Network_Lab/issues) for bug reports or feature requests.