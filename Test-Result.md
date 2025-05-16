# Test Results

## 1. Test Objectives

The purpose of testing the **Spaceborn** project is to ensure that all game functionalities — including gameplay mechanics, AI behaviors, UI elements, save/load operations, and system performance — meet the requirements defined in the SRS and operate reliably across target platforms.

---

## 2. Test Environment

- **Game Engine:** Unreal Engine 5.4  
- **Programming Languages:** C++, Blueprint  
- **Test System:**  
  - Windows 10  
  - Intel i5-9600K  
  - 16GB RAM  
  - NVIDIA GTX 1660  
- **Testing Tools:** Unreal Engine Debugger, In-game Console

---

## 3. Tested Features

| Feature                       | Test Case Description                                                                 | Expected Result                                           | Result |
|------------------------------|----------------------------------------------------------------------------------------|------------------------------------------------------------|--------|
| Save/Load System             | Save progress and load after restart                                                  | Game resumes from exact save state                        |  Passed |
| Procedural Map Generation    | Start multiple new games to check layout variety                                     | Distinct spaceship map generated each time                |  Passed |
| Resource Mini-Games          | Interact with oxygen, food, energy mini-games                                        | Game correctly adjusts resource levels                    |  Passed |
| ML Enemy Behavior            | Observe AI enemy adapting after repeated encounters                                 | Enemy becomes more efficient at tracking player           |  Passed |
| In-Game Menu Navigation      | Navigate: New Game, Load Game, Settings, Exit                                       | Buttons work and redirect appropriately                   |  Passed |
| UI/UX Responsiveness         | Use UI buttons for construction/defense/resource                                    | Relevant menus open, actions are executed                 |  Passed |
| Colonist Status System       | Monitor morale, health, productivity                                                 | Colonist data updates dynamically                         |  Passed |
| Combat Mechanics             | Deploy turrets/traps, engage mutant enemies                                         | Mutants react and take damage                             |  Passed |
| Error Handling (Corrupted Save) | Load a manually corrupted save file                                               | System returns to main menu with error                    |  Passed |
| Performance Under Load       | Spawn 5 AI enemies, trigger events                                                  | Game runs at >30 FPS with no lag                          |  Passed |
| Autosave System              | Complete mini-games and check autosave                                              | File generated; resumes from correct point                |  Passed |
| Settings Menu Functionality  | Change resolution, volume, display; save settings                                  | Settings persist and apply correctly                      |  Passed |
| Accessibility Features       | Enable colorblind mode and high contrast                                            | UI adapts appropriately                                   |  Passed |
| Point Cloud View             | Trigger exploration and view 3D data                                                | 3D visualization with zoom and pan works                  |  Passed |

---

## 4. Bug Reports & Fixes

| Bug ID  | Description                                 | Status  | Resolution                                 |
|--------|---------------------------------------------|---------|--------------------------------------------|
| B-101  | Save slot 3 failed to overwrite old file     |  Fixed | Added overwrite confirmation dialog        |
| B-102  | AI enemy stuck near closed doors             |  Fixed | Improved navigation mesh generation        |
| B-103  | Volume settings not saved between sessions   |  Fixed | Linked UI changes to persistent config     |
| B-104  | Mini-map not updating after events           |  Fixed | Added real-time map state refresh          |
| B-105  | UI overlap on low resolutions                |  Fixed | Adjusted HUD scaling and anchors           |

---

## 5. Conclusion

All core game systems have passed **functional**, **usability**, and **performance** testing. Identified bugs were resolved, and the game meets all defined requirements in the SRS. Additional improvements were implemented during development to enhance the overall **quality and stability** of *Spaceborn*.

---
