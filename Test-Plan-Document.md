# Test Plan – Spaceborn

## 1. INTRODUCTION

### 1.1 Version Control

| Version No | Description of Changes | Date |
|------------|------------------------|------|
| 1.0        | First Version          | TBD  |

### 1.2 Overview

Spaceborn is a space exploration and combat game developed using Unreal Engine 5.4 and hosted on GitHub. The game involves procedurally generated planets, enemy AI, hostage rescue missions, and mini-games aboard the player’s ship. The testing process will ensure core mechanics function correctly, including procedural generation, AI behavior, combat mechanics, and ship systems.

### 1.3 Scope

**Tested Features:**
- Procedural planet generation  
- AI enemy behavior  
- Hostage rescue missions  
- Spacecraft controls and movement  
- Mini-games on the spaceship  
- User interface and interactions  

**Excluded Features:**
- Graphical performance optimizations  
- Multiplayer mechanics (if applicable in future updates)  
- Advanced physics simulations beyond core gameplay  

### 1.4 Terminology

| Acronym | Definition |
|--------|------------|
| AI     | Artificial Intelligence |
| UE5.4  | Unreal Engine 5.4 |
| PCG    | Procedural Content Generation |
| NPC    | Non-Playable Character |

---

## 2. FEATURES TO BE TESTED

### 2.1 Procedural Planet Generation (PPG)
- Ensure planets generate unique terrain each time  
- Validate correct placement of hostages and enemies  

### 2.2 AI Enemy Behavior (AI-EB)
- AI should detect the player within a specified range  
- Enemies should attack when the player is in proximity  
- AI should navigate terrain properly  

### 2.3 Hostage Rescue Missions (HRM)
- Hostages should be interactable  
- Missions should be marked as complete upon successful rescue  

### 2.4 Spacecraft Controls (SCM)
- Ensure smooth movement in space  
- Validate collision detection with planets and objects  

### 2.5 Mini-Games (MG)
- Ensure all mini-games function correctly and provide rewards  

### 2.6 User Interface (UI)
- Menus should be accessible and functional  
- Mission objectives should be displayed correctly  

---

## 3. FEATURES NOT TO BE TESTED

- Graphics optimization for different hardware setups  
- Audio balancing and soundtrack testing  
- Future planned multiplayer features  

---

## 4. ITEM PASS/FAIL CRITERIA

| Criteria | Requirement |
|---------|-------------|
| Pass    | The feature works as intended with no game-breaking issues |
| Fail    | The feature does not function correctly or causes crashes |

### 4.1 Exit Criteria

- 100% of critical test cases executed  
- 95% of test cases pass  
- All high-priority test cases pass  

---

## 5. REFERENCES

- [Spaceborn GitHub Wiki](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-Spaceborn/wiki)

---

## 6. TEST DESIGN SPECIFICATIONS

### 6.1 Functional Areas and Subfeatures

**PPG – Procedural Planet Generation**  
- Subfeatures: Terrain formation, object placement  
- Test Cases: Ensure terrain is unique and objects are positioned correctly  

**AI-EB – AI Enemy Behavior**  
- Subfeatures: Enemy detection, attack behavior, navigation  
- Test Cases: AI detects player correctly, attacks, and moves properly  

**HRM – Hostage Rescue Missions**  
- Subfeatures: Hostage interaction, mission completion  

**SCM – Spacecraft Controls**  
- Subfeatures: Movement, collision detection  

**MG – Mini-Games**  
- Subfeatures: Functionality, rewards  

**UI – User Interface**  
- Subfeatures: Menu navigation, mission tracking  

---

### 6.2 Summary Test Case Table

| TC ID    | Requirements         | Priority | Scenario Description                                      |
|----------|----------------------|----------|-----------------------------------------------------------|
| PPG.01   | Procedural Generation| High     | Ensure a new terrain is generated each time               |
| AI-EB.01 | AI Behavior          | High     | Enemy detects player within 10m range                     |
| HRM.01   | Hostage Rescue       | High     | Hostage responds to player interaction                    |
| MG.01    | Mini-Games           | Medium   | Successfully complete mini-game and receive reward        |
| UI.01    | User Interface       | Low      | Mission objectives update correctly                       |
| LG.AD.01 | Login                | High     | Enter a valid admin user id and password                  |
| LG.AD.02 | Login                | High     | Invalid login shows error message                         |

---

## 7. DETAILED TEST CASES

### PPG.01 – Procedural Map Generation
- **Purpose:** Ensure each generated map is unique  
- **Estimated Time:** 10 minutes  
- **Procedure:**
  - [A01] Start new game  
  - [A02] Generate map  
  - [A03] Observe terrain  
  - [A04] Regenerate  
- **Verify:**
  - [V01] Unique layout  
  - [V02] Elements placed logically

---

### IMM.01 – Immersive Story
- **Purpose:** Ensure story progresses based on choices  
- **Estimated Time:** 8 minutes  
- **Procedure:**
  - [A01] Trigger story event  
  - [A02] Observe dialogue  
  - [A03] Make choice  
- **Verify:**
  - [V01] Story changes  
  - [V02] Voice, subtitles, animations synced

---

### FUN.01 – Fun Gameplay
- **Purpose:** Measure player enjoyment  
- **Estimated Time:** 15 minutes  
- **Procedure:**
  - [A01] Play for 15 min  
  - [A02] Evaluate pacing, challenge  
- **Verify:**
  - [V01] Not frustrating  
  - [V02] Encourages continued play

---

### UI.01 – Easy to Adapt UI
- **Purpose:** Ensure UI is intuitive  
- **Estimated Time:** 6 minutes  
- **Procedure:**
  - [A01] Navigate menus  
  - [A02] Play mission  
  - [A03] Change settings  
- **Verify:**
  - [V01] Responsive  
  - [V02] Elements visible  

---

### MAP.01 – Optimized Map Creation
- **Purpose:** Ensure efficient map generation  
- **Estimated Time:** 12 minutes  
- **Procedure:**
  - [A01] Generate map  
  - [A02] Move around  
  - [A03] Check for lag  
- **Verify:**
  - [V01] Load time OK  
  - [V02] FPS stable  

---

### MG.01 – Various Mini-Games
- **Purpose:** Ensure mini-games function properly  
- **Estimated Time:** 8 minutes  
- **Procedure:**
  - [A01] Play mini-game  
  - [A02] Win and check reward  
- **Verify:**
  - [V01] No errors  
  - [V02] Correct rewards  

---

### AI.01 – Smart AI Behavior
- **Purpose:** Ensure dynamic AI behavior  
- **Estimated Time:** 10 minutes  
- **Procedure:**
  - [A01] Spawn AI  
  - [A02] Engage  
- **Verify:**
  - [V01] AI reacts to player  
  - [V02] Seeks cover or flees  

---

### FIGHT.01 – Player and AI Combat
- **Purpose:** Ensure smooth and balanced combat  
- **Estimated Time:** 12 minutes  
- **Procedure:**
  - [A01] Combat with AI  
  - [A02] Use weapons  
- **Verify:**
  - [V01] Balanced AI  
  - [V02] Responsive dodging  
