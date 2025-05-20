# Spaceborn Game Test Plan

---

## INTRODUCTION

### Version Control

| Version No | Description of Changes | Date |
|------------|-------------------------|------|
| 1.0        | First Version           | TBD  |

---

## Overview

Spaceborn is a space exploration and combat game developed using Unreal Engine 5.4 and hosted on GitHub. The game involves procedurally generated planets, enemy AI, hostage rescue missions, and mini-games aboard the player’s ship. The testing process ensures core mechanics function correctly, including procedural generation, AI behavior, combat mechanics, and ship systems.

---

## Scope

The test plan covers major game mechanics including:

- Procedural planet generation  
- AI enemy behavior  
- Hostage rescue missions  
- Spacecraft controls and movement  
- Mini-games on the spaceship  
- User interface and interactions

**Excluded from this test plan:**

- Graphical performance optimizations  
- Multiplayer mechanics (if applicable in future updates)  
- Advanced physics simulations beyond core gameplay  

---

## Terminology

| Acronym | Definition                        |
|--------|------------------------------------|
| AI     | Artificial Intelligence            |
| UE5.4  | Unreal Engine 5.4                  |
| PCG    | Procedural Content Generation      |
| NPC    | Non-Playable Character             |

---

## FEATURES TO BE TESTED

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

## FEATURES NOT TO BE TESTED

- Graphics optimization for different hardware setups  
- Audio balancing and soundtrack testing  
- Future planned multiplayer features  

---

## ITEM PASS/FAIL CRITERIA

| Criteria | Requirement |
|---------|-------------|
| **Pass** | The feature works as intended with no game-breaking issues. |
| **Fail** | The feature does not function correctly or causes crashes.  |

### Exit Criteria

- 100% of critical test cases executed  
- 95% of test cases pass  
- All high-priority test cases pass  

---

## REFERENCES

- [GitHub Wiki - Spaceborn Project](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-Spaceborn/wiki)

---

## TEST DESIGN SPECIFICATIONS

### Procedural Planet Generation (PPG)

**Subfeatures:** Terrain formation, object placement  
**Test Cases:** Ensure terrain is unique and objects are positioned correctly  

---

### Test Case Summary

| TC ID     | Requirements     | Priority | Scenario Description                            |
|-----------|------------------|----------|--------------------------------------------------|
| PPG.01    | Procedural Generation | High     | Ensure a new terrain is generated each time     |
| AI-EB.01  | AI Behavior       | High     | Enemy detects player within 10m range           |
| HRM.01    | Hostage Rescue    | High     | Hostage responds to player interaction          |
| MG.01     | Mini-Games        | Medium   | Successfully complete mini-game and receive reward |
| UI.01     | User Interface    | Low      | Mission objectives update correctly             |

---

## DETAILED TEST CASES

### PPG.01 - Procedural Map Generation

- **Purpose:** Ensure unique and logical map generation  
- **Estimated Time:** 10 minutes  
- **Procedure:**  
  1. Start new game  
  2. Generate map  
  3. Observe terrain and elements  
  4. Restart and regenerate  
  5. Verify layout uniqueness and logical object placement  

---

### IMM.01 - Immersive Story

- **Purpose:** Ensure interactive and coherent storytelling  
- **Estimated Time:** 8 minutes  
- **Procedure:**  
  1. Trigger story event  
  2. Observe dialogues and animations  
  3. Make a story-affecting choice  
  4. Verify story progression and sync  

---

### FUN.01 - Fun Gameplay

- **Purpose:** Measure enjoyment and game loop quality  
- **Estimated Time:** 15 minutes  
- **Procedure:**  
  1. Play for 15 minutes  
  2. Evaluate pacing and difficulty  
  3. Verify reward systems  

---

### UI.01 - Easy to Adapt User Interface

- **Purpose:** Validate user-friendliness of UI  
- **Estimated Time:** 6 minutes  
- **Procedure:**  
  1. Navigate menus  
  2. Play mission  
  3. Change settings  
  4. Check visibility and responsiveness  

---

### MAP.01 - Optimized Map Creation Phase

- **Purpose:** Ensure map generation is efficient  
- **Estimated Time:** 12 minutes  
- **Procedure:**  
  1. Generate map and measure loading  
  2. Move around and observe FPS  
  3. Detect lag or missing assets  

---

### MG.01 - Various Mini-Games

- **Purpose:** Confirm mini-games function and reward correctly  
- **Estimated Time:** 8 minutes  
- **Procedure:**  
  1. Start and play mini-game  
  2. Check for errors and reward distribution  

---

### AI.01 - Smart AI Behaviors

- **Purpose:** Test dynamic AI reactions  
- **Estimated Time:** 10 minutes  
- **Procedure:**  
  1. Spawn AI  
  2. Move and attack AI  
  3. Observe logical reactions and strategy  

---

### FIGHT.01 - Player and AI Combat

- **Purpose:** Validate combat mechanics and balance  
- **Estimated Time:** 12 minutes  
- **Procedure:**  
  1. Engage AI in combat  
  2. Use different weapons  
  3. Observe AI reactions, fairness, and fluidity  

---

