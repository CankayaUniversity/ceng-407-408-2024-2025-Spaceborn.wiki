1	Introduction

1.1	Purpose

The purpose of this document is to provide a detailed overview of the "Spaceborn" project, including its objectives, requirements, technological specifications, risks, and an analysis of existing solutions. It is intended to guide the project development team and stakeholders in understanding and aligning on the goals and direction of the project.

1.2	Scope 	

1.2.1	Software Product Identification

The software product to be developed is called "Spaceborn". It is a single-player survival and puzzle-based game designed to be played on PCs. The game integrates various systems, including resource management mini-games, AI-driven alien threats, and procedural map generation, to create a unique survival experience in a confined spaceship setting. 

1.2.2	Software Product Capabilities

What the software will do:

•	Resource Management: Players will solve mini-games (e.g., puzzles for oxygen restoration, power rerouting) to maintain vital spaceship systems and ensure the survival of human embryos onboard.

•	Alien Encounters: The game features multiple types of alien threats, including an intelligent machine-learning-driven enemy that adapts and attempts to track the player.

•	Procedural Map Generation: Each gameplay session will have a uniquely generated spaceship layout to enhance replayability.

•	Solo Experience: The game is designed for single-player use, optimized for smooth performance on mid-range systems.

•	Immersive Storyline: Players uncover the backstory of the mutants, the spaceship's mission, and their ultimate objective while trying to survive until help arrives.

What the software will not do:

•	The game will not include multiplayer or online functionality.

•	It will not feature external modifications or integrations beyond the core gameplay mechanics.

1.2.3	Application and Benefits

Application of the Software:

"Spaceborn" immerses players in a high-stakes survival experience where they must rely on critical thinking, problem-solving, and strategic decision-making to manage resources and avoid alien threats.

Relevant Benefits, Objectives, and Goals:

•	Replayability: Procedural map generation and dynamic alien AI behaviors create a unique experience with every playthrough.

•	Engaging Gameplay: Mini-games add depth to resource management, making routine survival tasks interactive and challenging.

•	Cognitive Challenge: The machine-learning-powered enemy adds unpredictability, testing the player’s adaptability and decision-making under pressure.

•	Optimization: Designed to deliver a smooth, visually stunning experience even on mid-range systems, increasing accessibility.

•	Story-Driven Engagement: A compelling narrative keeps players motivated and emotionally invested in the survival of the characters and their mission.

1.2.4	Consistency with Higher-Level Specifications

•	The description aligns with the overarching system requirements, including the integration of mini-games for resource management, the use of Unreal Engine (C++) for development, and Python for machine learning implementation. These ensure the game meets its objectives of delivering an optimized, engaging, and replayable survival experience.

•	Similar products such as "Frostpunk" and "Subnautica" serve as inspirations, demonstrating how resource management and survival can be intricately tied to player engagement. Additionally, games like "Alien: Isolation" showcase the tension and unpredictability of being hunted by adaptive AI, a feature reflected in the machine learning-driven alien encounters in "Spaceborn." Lastly, the procedural generation mechanics align with approaches used in games like "No Man's Sky", ensuring each session offers unique and fresh gameplay experiences.

1.3	Glossary

A table of definitions, terms, and abbreviations used in this document

![image](https://github.com/user-attachments/assets/3e4a479d-da94-4b6f-bf0c-9d8faf8174f9)

1.4	Overview

Spaceborn combines strategy, defense, and story-driven gameplay to provide players with a space survival experience. Unlike existing survival games, the game takes place within a confined ship environment and encourages exploration of new procedurally generated sections with space objects.

1.5	Version History

Provide a table of table of changes to this document

![image](https://github.com/user-attachments/assets/aa989db7-989e-44a7-b1ac-21eaf7e60320)

2	Overall Description

2.1	Product Perspective

Spaceborn is an independent, self-contained software product designed as a single-player survival game. The product is not a component of a larger system and operates as a standalone application. However, it relies on integration between Unreal Engine, C++, and Python for core functionalities such as game mechanics, procedural map generation, and machine-learning-driven alien behaviors.

The game operates under various constraints and interfaces to provide an optimized and seamless gaming experience. A block diagram is included to illustrate the major components of the system, their interconnections, and interfaces.

2.1.1	System Interfaces

Spaceborn will be developed using either Unity or Unreal Engine and will be compatible with the following systems:

•	Operating Systems: Windows and macOS, with future plans for Linux compatibility.

•	Hardware Requirements: Mid-range gaming PCs with sufficient resources to support real-time rendering and procedural generation.

•	Game Engine:
Unity: Known for its flexibility and user-friendly environment, Unity supports efficient procedural generation and 2D/3D asset integration.
Unreal Engine: Offers high-quality rendering capabilities and advanced physics simulation for a visually immersive experience.
Both engines provide the tools required to implement Spaceborn's core mechanics, including procedural map generation, AI systems, and user interfaces. The final decision will depend on the project team's expertise and the specific features prioritized during development.
2.1.2	User Interfaces

The user interface of Spaceborn will be developed using either Unity or Unreal Engine, depending on the final selection for the game engine. The design focuses on user-friendliness and simplicity to ensure an intuitive experience for players. The main menu includes options such as “New Game,” “Load Game,” “Settings,” and “Exit Game.” The Settings screen allows players to adjust parameters like “Music Volume,” “Resolution,” “Display Mode,” and “Control Sensitivity.” The in-game menu provides options for adjusting “Music Volume,” “Resolution,” and “Display Mode” while also featuring buttons for “Save,” “Cancel,” and “Quit Game.” 

The gameplay screen is designed for clarity: 

•	The top of the screen displays critical resources such as oxygen, energy, and food levels. 

•	The bottom left features a timeline and a minimap for easy navigation and time management.

•	Additional functionalities, such as resource allocation, construction, and defense options, are accessible through dedicated buttons located at the bottom of the screen.

•	This interface ensures seamless navigation and interaction within the game, enhancing the player's immersion in the Spaceborn environment.


2.1.3	Hardware Interfaces

Spaceborn will utilize standard PC controls and hardware interfaces to provide an optimal gaming experience. The game will require the following:

•	PC Devices: Spaceborn will run on devices with Windows or macOS. Future compatibility with Linux-based systems may also be considered.

Supported Devices: Mid-range PCs with the following configuration:
Minimum: 8 GB RAM, quad-core processor, and GTX 1050 or equivalent GPU.
Recommended: 16 GB RAM, RTX 3060 or higher GPU.

•	Input Devices: The keyboard will be used for essential gameplay functions such as movement, shortcuts, and resource management. The mouse will enable navigation, object selection, and interaction with in-game menus and systems. Future updates may include support for gaming controllers for players who prefer this input method.

•	Ports/Protocols: Game saves are stored locally; no external devices or connections are necessary.
2.1.4	Software Interfaces

•	Operating System Compatibility:

Spaceborn will be compatible with major desktop operating systems, including Windows and macOS.
The game engine, Unity or Unreal Engine, will provide a stable framework for UI creation, rendering, and core game mechanics.

•	Procedural Generation:
The chosen engine (Unity or Unreal Engine) will manage the procedural generation of maps and events to ensure unique gameplay experiences.
Algorithms for randomization and resource placement will be seamlessly integrated.

•	Physics Computations:
Both Unity and Unreal Engine provide robust physics systems. These will be used to handle object collisions, environmental effects, and crew movement within the spaceship environment.

•	Character and Object Animations:
The animation tools in Unity or Unreal Engine will ensure smooth transitions and realistic behaviors for characters, objects, and enemies, creating an engaging and visually appealing game.

2.1.5	Communications Interfaces

Spaceborn operates offline and does not require network communications. However, communication protocols between the game engine and Python are facilitated locally through API calls or shared libraries.

2.1.6	Memory Constraints

Primary Memory: Requires a minimum of 8 GB of RAM for smooth gameplay.

Secondary Memory: The game requires approximately 10 GB of storage space for installation and save files.
2.1.7	Operations

Normal Operations:
•	Players interactively solve puzzles, manage resources, and evade enemies.

Backup and Recovery:
•	Autosave system triggers after completing major objectives, such as solving puzzles or escaping alien encounters.
•	Manual save option available during safe zones.


2.1.8	Site Adaptation Requirements

Data Initialization: The procedural map generation requires predefined templates and initialization sequences specific to gameplay themes.

Adaptation Features: The game engine includes scalability settings, allowing it to adjust graphical fidelity based on the system's hardware capabilities.


2.2	Product Functions
Procedural Map Generation:
•	The game dynamically generates a unique spaceship layout for every playthrough, ensuring replayability and unpredictability.


Resource Management Mini-Games:
Players interact with engaging mini-games to manage critical systems such as:
•	Oxygen Supply: Maintaining breathable air for survival.
•	Power Distribution: Allocating limited energy to different systems.
•	Embryo Preservation: Keeping embryos stable and alive under resource constraints.


Machine Learning-Driven Alien AI:
•	One of the alien enemies uses a machine learning algorithm to adapt its behavior based on player actions, creating an intelligent and evolving challenge.


Enemy Variants and Combat:
•	Different types of alien creatures with distinct abilities attack the player, requiring strategic planning and fast reflexes to survive.
•	Combat includes defensive tools, stealth mechanics, and environmental traps.

Survival Mechanics:
•	Players must evade enemies while managing health and stress levels, creating a tense and immersive experience.


Progression and Story Unfolding:
•	Completing resource tasks and evading threats gradually reveals the mysterious origins of the mutants and the true mission of the spaceship.


Save and Load System:
•	Autosave functionality ensures progress is retained after critical events. Manual saves are available in safe zones.


Optimized Performance:
•	The game ensures a smooth experience even on mid-range hardware by offering scalable graphics and efficient memory usage.


Logical Organization of Functions
The game functions are interdependent:
•	Resource Management directly impacts survival mechanics, as depleted resources increase vulnerability to alien threats.
•	Procedural Map Generation creates a unique environment that dictates the placement of resources and enemy behavior.
•	Machine Learning AI adjusts based on player strategies, making each playthrough a unique challenge.



2.3	User Characteristics
The intended users of Spaceborn include a diverse audience of gamers with varying levels of experience and technical expertise. The general characteristics of the target user base are as follows:

Educational Level:
•	No specific educational qualifications are required, but users should possess basic literacy and comprehension skills to follow tutorials and in-game instructions.

Gaming Experience:
•	Beginner to Intermediate Gamers: The game includes intuitive tutorials and guided objectives to accommodate users new to survival or resource management games.
•	Experienced Gamers: Procedural maps and machine-learning-driven AI provide unique challenges for seasoned players seeking replayability and strategic depth.

Demographics:
•	Age Group: 16 and above, as the game includes intense survival mechanics and suspenseful encounters that may not be suitable for younger players.
•	Interest Areas: Fans of survival, science fiction, horror, and strategic resource management games are the primary audience.

Impact on Design and Requirements:
The user characteristics influence several aspects of the game’s design:

•	Ease of Use: Simple and intuitive user interfaces, supported by an optional tutorial mode.
•	Scalability: Difficulty levels allow beginners to enjoy the game while providing a challenge to experienced gamers.
•	Accessibility: Optimized for mid-range systems to ensure a wide audience can access the game.
•	Replayability: Procedural content and evolving AI provide engaging experiences for players seeking variety and depth.

2.4	Constraints
The development of Spaceborn is subject to the following constraints:

Technological Constraints
•	The game must be developed using either Unity or Unreal Engine, limiting the available development tools and requiring the team to work within the capabilities and limitations of the chosen engine. Procedural generation algorithms and AI systems must be implemented efficiently to ensure real-time performance on mid-range gaming systems.

Resource Constraints
•	The team has a limited number of members with specialized skills, such as 3D modeling, AI programming, and game design. Cross-training is required to ensure all critical tasks are addressed. Available hardware and software licenses may limit the tools and resources that can be utilized.

Temporal Constraints
•	The project timeline is constrained to a fixed academic schedule, with specific milestones to be completed within weekly sprints and a final deadline for project submission.

Budget Constraints
•	Financial resources are limited to available institutional or personal funding, restricting the ability to acquire premium software tools, high-end hardware, or external services.

Design Constraints
•	The game must support procedurally generated maps and events while maintaining balanced gameplay and performance. It must also provide an engaging user interface and intuitive controls suitable for a broad audience.

Market Constraints
•	The game faces competition from established titles with similar mechanics, such as RimWorld and Subnautica, necessitating a focus on unique features and a compelling gameplay experience. By understanding and addressing these constraints, the Spaceborn team aims to deliver a high-quality product within the available resources and timeline.

2.5	Assumptions and Dependencies
The following assumptions and dependencies are critical for the successful development of Spaceborn and may affect the requirements outlined in this SRS:

•	Game Engine Availability and Selection: It is assumed that either Unreal Engine or Unity will be available for development throughout the project lifecycle. If, for any reason, the chosen engine is not available or fails to meet the requirements for gameplay, performance, or machine learning integration, the project scope may need to be reassessed and the development timeline adjusted.

•	Machine Learning Libraries and Python Integration: The game will rely on Python for machine learning integration (e.g., AI behavior and procedural generation). It is assumed that necessary libraries (such as TensorFlow, Keras, or PyTorch) will be compatible with the chosen game engine. Any limitations in integrating Python libraries with Unreal Engine or Unity could impact the design and AI features.

•	System Requirements and Hardware Constraints: The game will be developed for mid-range gaming PCs, with the assumption that players will have a system meeting basic specifications (e.g., 8GB RAM, mid-range GPU). If the hardware capabilities change significantly during development, it may require adjustments in graphics, performance optimization, and the overall game experience.

•	Third-Party Software and Tools: The project will use third-party tools for tasks like asset creation, procedural generation, and possibly sound effects. It is assumed that these tools will remain compatible with the chosen engine and that licensing costs will be affordable. Any changes to the availability, pricing, or compatibility of these tools could impact the development process.

•	Procedural Generation Requirements: The assumption is that procedural generation will remain feasible and scalable within the constraints of the chosen game engine. If limitations arise in implementing a truly randomized experience, adjustments to the game’s replayability and map design may be needed.

•	Testing and Debugging Tools: It is assumed that suitable testing and debugging tools will be available and integrated with the development environment. If any tools become unavailable or incompatible, alternative solutions will need to be evaluated to maintain testing standards.

•	Console Porting: The assumption is that once the PC version is stable, the game will be ported to consoles. This process will depend on the compatibility of the chosen engine with console platforms and the necessary adjustments for control schemes, performance, and hardware limitations. If console porting proves too complex or incompatible, the scope may be adjusted to focus solely on PC platforms.

•	User Base and Feedback: It is assumed that the target user base for Spaceborn will remain consistent with the current market research, with a preference for survival and strategy games. Any significant shift in player expectations or trends may require changes in gameplay mechanics or feature prioritization.

2.6	Apportioning of Requirements

The following features and functionalities are identified as enhancements that may be included in future versions of Spaceborn. These are not critical to the core gameplay and can be delayed for later updates:

•	Advanced Machine Learning for Enemy AI: Expanding the machine learning-driven AI to incorporate collaborative strategies among enemies or adapt to multiple playstyles more dynamically.

•	Console Porting: Developing versions compatible with major gaming consoles, such as PlayStation, Xbox, and Nintendo Switch. This includes optimizing performance, adjusting controls, and ensuring compliance with platform-specific requirements.

•	Game Engine Selection: The final decision between Unreal Engine and Unity will be delayed to a future phase. This allows for an evaluation of each engine’s capabilities in terms of graphical fidelity, performance, and integration with machine learning and procedural generation systems.

3	Specific Requirements
This section outlines all the software requirements for the Spaceborn game, providing the necessary details to design, implement, and test the system. These requirements cover the inputs, outputs, and all functions the system must perform to meet the expectations of users and ensure successful gameplay.

3.1	External Interface Requirements
This section describes the inputs and outputs for Spaceborn. It includes data formats, interaction methods, and system responses to external stimuli.

3.1.1	Input and Output Overview:

Name of Item: Player Input (e.g., Movement, Interaction)

•	Purpose: To allow players to control their character and interact with the game world.

•	Source of Input: Player actions through keyboard/mouse/controller.

•	Valid Range: Movement range within the game map (0–1000 units).

•	Timing: Input is processed in real-time during gameplay.

•	Relationships to Other Inputs/Outputs: Player movement affects the AI behavior, resource collection, and environmental changes.

Name of Item: AI Behavior Update (Mutants, Enemies)

•	Purpose: To process AI decisions and update the behaviors of mutants and enemies based on player interactions.

•	Source of Input: AI algorithms that analyze player position and actions.

•	Output: Mutant movement, attacks, or strategy changes.

•	Valid Range: Behavior can range from passive (avoidance) to aggressive (attack).

•	Timing: AI behavior updates every 1-2 seconds, triggered by player interactions or environmental changes.

•	Relationships to Other Inputs/Outputs: AI behavior is influenced by player actions and environmental conditions.

Name of Item: Save Game Data

•	Purpose: To allow players to save and load their game progress.

•	Source of Input: Player action (Save command).

•	Output: A saved game file, including player inventory, AI states, and resource levels.

•	Valid Range: Save game data must include up to 3 game slots for multiple save states.

•	Timing: Save operation happens when the player manually saves or at checkpoints.

•	Relationships to Other Inputs/Outputs: Saves include data from the current game session, which may include all player interactions and progress.

3.2	Functional Requirements

3.2.1	Save Game Functionality

•	Introduction/Purpose of Feature: This feature allows players to save their current progress in Spaceborn, including game state, inventory, and resource levels.

•	Stimulus/Response Sequence:

Stimulus: The player presses the "Save" button or triggers the save command from the menu.

Response: The system stores the game state (including player progress, resources, and AI states) and provides a confirmation message, such as "Save Successful."

•	Associated Functional Requirements:
The system shall save the player’s progress, including inventory, resources, completed mini-games, and AI behaviors.
The system shall provide multiple save slots for players to choose from and manage their progress.

3.2.2	AI Behavior Updates

•	Introduction/Purpose of Feature: This feature ensures the AI behavior of mutants and enemies is updated based on player interactions and events in the game.

•	Stimulus/Response Sequence:

Stimulus: Player actions such as movement, attacking, or interacting with certain game elements (e.g., triggering alarms).

Response: The AI system updates the mutants' behaviors, such as attacking, avoiding, or preparing for a counteraction based on the player's actions.

•	Associated Functional Requirements:

The system shall update the AI behavior of mutants in real-time as the player interacts with the environment.

The system shall track and adjust the mutant's AI state based on factors such as health, aggression level, and location.

3.2.3	Resource Management

•	Introduction/Purpose of Feature: 

This feature manages the collection and consumption of resources (e.g., food, oxygen, energy) within the colony and the spaceship.

•	Stimulus/Response Sequence:

Stimulus: The player interacts with the environment, collects, or uses resources.
Response: The system updates the resource count and adjusts the colony’s status accordingly (e.g., when resources are low, the game may prompt the player for action).

•	Associated Functional Requirements:

The system shall track and update resource levels, including food, oxygen, and energy.
The system shall alert the player when resources are running low or when certain thresholds are reached. requirements define the specific actions the system must perform in response to inputs and how it should process and generate outputs.

3.2.4	Main Menu Use Case

Brief Description:

The use case diagram outlines a main menu that provides users with several options to engage with the system. The main menu includes the following features: starting a new game, loading a saved game, accessing settings, and exiting the application.

Initial Step by Step Description:

1. New Game:When the player clicks on the "New Game" option, a fresh gaming session begins.  

2. Load Game: Upon selecting the "Load Game" option, a list of previously saved game sessions is displayed.  

3. Settings: Choosing the "Settings" option brings up a configuration panel for adjusting various game parameters.  

4. Exit: Selecting the "Exit" option ends the current session or closes the application.


![image](https://github.com/user-attachments/assets/ea17f3d0-2d10-4012-b4c9-5daf4ccf35c0)

Figure 1: Main Menu Use Case [1]


3.2.5	Gameplay Use Case

3.2.5.1	Brief Description: 

Players utilize Resource Data to access essential information about critical resources like oxygen, energy, and food, guiding their strategic actions. Colonist Data provides details on the health, morale, and productivity of each colonist aboard the spaceship. Specialized Systems Data offers insights into the status of vital systems like oxygen generators, power grids, and food production units. The Timeline & Minimap help players track progress, locate areas of interest, and identify threats in the environment. The Stop-Start feature enables players to control the pace of gameplay, pausing during critical decision-making or real-life interruptions. In-Game Settings offer customization options similar to the main menu, allowing players to adjust graphics, sound, and controls.

Interactive buttons such as Resource Management, Construction, and Defense provide targeted menus for managing resources, building systems, and organizing the spaceship’s defense mechanisms. The Abilities Button allows players to activate special abilities, such as boosting colonist morale or temporarily increasing resource production. The Selected Button Option serves as a confirmation interface, showing the player's choices for actions or upgrades before finalizing them.

Additionally, players can engage in mini-games during specific events, such as repairing systems or countering hostile mutant attacks. Successful completion of these mini-games provides strategic advantages, such as temporarily enhanced defenses or bonus resources, helping players stay ahead of challenges.

3.2.5.2	Initial Step-by-Step Description:

Resource Data: Players can review Resource Data to monitor critical resources like oxygen, food, and energy. This allows them to allocate resources efficiently and address shortages.

Colonist Data: Players navigate to the Colonist Data section to access specific information about each colonist's health, morale, and productivity. This helps prioritize medical care or allocate work tasks.

Specialized Systems Data: Users examine Specialized Systems Data to assess the operational status of key spaceship systems, such as oxygen generators, energy grids, and food production units. Malfunctions or inefficiencies are highlighted for repair or upgrades.

Timeline & Minimap: The Timeline & Minimap feature enables players to track in-game progress, identify threats, and explore new areas of the spaceship or nearby objects in space. It ensures players remain aware of the overall game context.

Stop-Start: The Stop-Start functionality allows players to pause or resume gameplay, providing control over the pacing during critical moments, such as system malfunctions or combat scenarios.

In-Game Settings: Accessing the In-Game Settings menu lets players adjust parameters like graphics, sound, and resolution. Save, load, and exit options are also available for flexibility during gameplay.

Resource Management Button: Clicking on the Resource Management Button opens a menu displaying available resources and their usage. Player can reallocate resources to prioritize critical systems during shortages.

Construction Button: Selecting the Construction Button shows a list of structures and systems available for building or upgrading. Information about resource costs and benefits is provided to guide strategic decisions.

Defense Button: The Defense Button allows players to deploy or upgrade defensive systems, such as turrets, traps, or shields, to counter mutant threats. Strategies for covering vulnerable areas are emphasized.

Button Option: The Selected Button Option interface previews all chosen actions, such as resource reallocation, construction plans, or defensive measures. Players can confirm or modify their decisions before finalizing.

Mini-Games: During key events, such as system repairs or mutant attacks, players can engage in mini-games to gain advantages. For example: 

•	Successfully completing a repair mini-game restores a critical system faster.

•	Winning a combat mini-game temporarily boosts defenses or damages attacking mutants.

•	Completing an exploration mini-game unlocks bonus resources or rare upgrades.

![image](https://github.com/user-attachments/assets/fd8002c9-a46c-44bb-a8e3-6a454a5a2bcb)

Figure 2: Gameplay Use Case [1]

3.2.6	In-Game Settings Menu Use Case

3.2.6.1	Brief Description

The use case diagram describes a settings menu where player can adjust Music Volume, Resolution, and Display Mode. They also have options to Cancel changes, Save modifications, or Quit the Game, providing a straightforward and user-friendly interface for customizing their preferences within the system.

3.2.6.2	Initial Step-by-Step Description

Music Volume: Player can adjust the background music volume to their preference.

Resolution Button: Player can modify the game’s resolution to fit their PC’s display capabilities.

Display Mode: Player can toggle between fullscreen and windowed modes for the game.

Cancel Button: This option allows players to discard any changes made during the session.

Save Button: This option saves all adjustments made to the settings.

Quit Game: Selecting this button takes the player back to the main menu, ending the current session. 

![image](https://github.com/user-attachments/assets/cde49bbf-af1f-4240-856f-bb7c9482e104)

Figure 3: In-Game Settings Menu Use Case [1]

3.3	Error Handling
The system must handle errors gracefully, ensuring that any issues do not disrupt the player’s experience.

•	The system shall display a meaningful error message if the save file is corrupted or if there is a failure in saving or loading game data.

•	The system shall provide recovery options, such as retrying or returning to the main menu in case of save/load failure.

•	The system shall ensure that AI behavior remains consistent and error-free even when unexpected player actions occur.

3.4	Performance Requirements

The Spaceborn game should meet the following performance criteria to ensure a smooth gameplay experience:

The system shall load saved game data within 5 seconds.

The system shall update AI behavior for all mutants/enemies in real-time with no noticeable lag or delay.

The system shall handle up to 5 simultaneous AI agents (mutants) without affecting frame rates or gameplay performance.

Smooth and latency-free simulation visuals are crucial for maintaining a high level of immersion, and achieving this depends on various aspects of the user's PC. The minimum requirements include:

OS: Windows 7 or better

Processor: Intel i5 3.1 Ghz Quad Core

Memory: 2 GB RAM

Graphics: Nvidia GTX 660 / Radeon HD 7800 or better

Recommended Display Resolution: 1440x900

3.5	Logical Database Requirements

The Spaceborn game will include a database to store key information required for gameplay, focusing on saved game data and AI behavior. The following logical database requirements apply:

Types of Information Used by Various Functions:

•	Save Game Data: Player progress, inventory, completed mini-games, and unlocked resources.

•	AI Behavior Data: Information on mutant/alien types, their locations, and behavior patterns.

Frequency of Use:

•	Save Game Data: Accessed during save/load operations to store and retrieve player progress.

•	AI Behavior Data: Accessed during gameplay to update and retrieve enemy locations and behavior decisions.

Accessing Capabilities:

•	Read: Used to load saved game data and AI behavior states.

•	Write: Used to update player progress,and modify AI behavior patterns as the game progresses.

Data Entities:

•	Player (ID, Name, Progress)

•	Mutants/Enemies (ID, Type, Location, Behavior)

Relationships:

•	Player ↔ Save Game: A player’s progress is saved and loaded between sessions.

•	Mutants ↔ AI Behavior: Mutants have specific behaviors stored in the database based on game progress.

Integrity Constraints:

•	Data Integrity: Save game data must be accurate and consistent between sessions.

•	AI Behavior Integrity: Mutant/alien behavior data must align with game progression and previous interactions.

Data Retention Requirements:

•	Saved Games: Retained between sessions, with each saved game lasting at least one year from the last gameplay session.

•	AI Behavior Data: Retained throughout the session and adjusted based on player actions.

3.6	Design constraints

The following design constraints will be imposed on the Spaceborn project based on external standards, hardware limitations, and gameplay requirements:

•	Game Engine and Machine Learning Constraints:
The choice of game engine (Unreal Engine or Unity) will dictate certain design decisions, including rendering techniques, AI behavior implementation, and memory management. The machine learning models used for AI (such as for mutant behavior) must be compatible with the selected game engine, which could restrict certain algorithms or performance features.

•	Hardware Limitations:
The game must be optimized to run efficiently on mid-range gaming PCs. This includes managing memory usage, optimizing frame rates, and ensuring smooth gameplay on typical consumer-grade hardware.
The game must also be scalable for possible future console ports, which could introduce additional hardware constraints, such as optimizing for lower RAM and CPU capacities.

3.6.1	Standards compliance

While Spaceborn will not be subject to specific industry regulatory standards, the following general compliance and best practices will be followed:

•	Data Integrity Standards:
The game must follow basic data integrity standards to ensure that saved games and player progress are preserved between sessions. Backup mechanisms and error handling for corrupted save files will be implemented.

•	Privacy Standards for Player Data:
Any player data (e.g., saved games) will be stored and handled securely, following industry standards for privacy and data protection.

•	Accessibility Standards:
The game will incorporate accessibility features such as customizable key bindings, colorblind modes, and subtitle options to ensure it is accessible to a wide audience.

•	Logging and Debugging Standards:
During development, logging standards will be followed to track errors and gameplay issues, ensuring that bugs are logged and traced back for resolution. These logs will be stored securely and not include any personally identifiable information.

3.7	Software System Attributes
3.7.1	Reliability

The reliability of the "Spaceborn" will be established through:

•	Rigorous testing of mini-games (e.g., puzzles for oxygen generation, energy restoration) to ensure they function correctly under all scenarios.

•	Stress testing the procedural map generation and alien behavior to guarantee stable performance across varying gameplay conditions.

•	Fail-safe mechanisms for critical components, such as preserving embryonic status even during unexpected disruptions.

•	Backup systems to restore the latest gameplay state in case of crashes.

3.7.2	Availability

This To ensure high availability for "Spaceborn":

•	Checkpoint System: Autosave functionality will activate at key milestones, such as after solving a mini-game or escaping alien encounters.

•	Recovery: If the game unexpectedly shuts down, the recovery system will reload the most recent checkpoint seamlessly.

•	Restart Capability: Allow individual systems (e.g., machine learning-driven AI modules) to restart independently in case of failure, preventing complete game downtime.

3.7.3	Security

To ensure high availability for "Spaceborn":

•	Checkpoint System: Autosave functionality will activate at key milestones, such as after solving a mini-game or escaping alien encounters.

•	Recovery: If the game unexpectedly shuts down, the recovery system will reload the most recent checkpoint seamlessly.

•	Restart Capability: Allow individual systems (e.g., machine learning-driven AI modules) to restart independently in case of failure, preventing complete game downtime.

3.7.4	Maintainability

Spaceborn will be designed for ease of maintenance through:

•	Modular Architecture: Each system(mini games, procedural map generation, and AI behavior) will function as independent modules to simplify debugging and updates.

•	Documentation: Comprehensive documentation for the C++, Python, and Unreal Engine components will ensure maintainability.

•	Standardized Coding Practices: Adhere to best practices in both C++ and Python, utilizing design patterns and consistent naming conventions.

•	Version Control: Use GitHub for source code versioning, enabling efficient rollback and collaborative development.

3.7.5	Portability
The portability of "Spaceborn" will ensure performance on a range of devices:
•	Proven Tools: Utilize Unreal Engine and its cross-platform capabilities for seamless deployment on PC and future console support.

•	Language Choices: Use C++ and Python for platform-independent development.

•	Optimization: Prioritize optimization techniques, such as efficient asset loading and lightweight AI computations, to ensure smooth performance even on mid-range PCs.

4	References

The resources used to produce this document should be listed here and referenced in the relevant text of this document

[1] Software Engineeering Department, "Graduation Projects," SENG, [Online]. Available: https://seng.cankaya.edu.tr/graduation-projects/. [Accessed 28 June 2024].
