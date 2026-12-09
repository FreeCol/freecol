### Impact Analysis Report

**Student ID:** 25125754
**Project:** FreeCol
**Topic:** Combat Casualty Calculation: Introduction of Morale and Support Unit Modifiers

#### A1. CR Classification

**Type:** Functional Enhancement
**Reasoning:** This Change Request (CR) aims to introduce new gameplay mechanics—specifically "Morale" and "Support Unit" factors—into the existing combat system. It is not fixing a bug but enhancing the strategic depth and realism of the FreeCol game.

#### A2. Impact Analysis Phase

**Phase:** Maintenance Phase
**Reasoning:** FreeCol is an existing, mature open-source project. This analysis is conducted to assess the impact of adding new features to the legacy codebase without disrupting existing functionalities.

#### A3. The Five Core Sets

**1. SIS (Starting Impact Set)**

- **Definition:** The set of software entities that are directly modified to implement the CR.
- **FreeCol Context:**
    - `net.sf.freecol.common.model.Unit`: Needs new attributes for `morale` (integer) and methods to calculate support bonuses.
    - `net.sf.freecol.server.model.Combat`: The core logic class where the damage formula needs to be updated to include the morale factor.

**2. CIS (Change Impact Set)**

- **Definition:** The set of entities that depend on the SIS and may be indirectly affected.
- **FreeCol Context:**
    - `net.sf.freecol.client.gui.panel.UnitLabel`: The UI component displaying unit stats needs to show the current morale level.
    - `net.sf.freecol.common.model.Specification`: Game configuration files (XML) may need updates to define morale curves or support multipliers.

**3. AIS (Architectural Impact Set)**

- **Definition:** The set of architectural elements (patterns, styles) affected by the change.
- **FreeCol Context:**
    - **MVC Pattern:** The Model layer (`Unit.java`) is changed, requiring updates to the View layer (GUI) to reflect the new state.
    - **Serialization:** Since `Unit` objects are saved/loaded, the new `morale` field must be handled in the XML serialization/deserialization logic (FreeColObject).

**4. EIS (Environment Impact Set)**

- **Definition:** External environment or tools affected.
- **FreeCol Context:**
    - **Save/Load System:** Existing save games might need a migration script or default value handling for the new `morale` attribute to prevent crashes when loading old versions.

**5. RIS (Requirement Impact Set)**

- **Definition:** The set of requirements that are modified or added.
- **FreeCol Context:**
    - **Game Rules:** The rule "Combat strength is based solely on attack/defense" is modified to "Combat strength is modified by morale and adjacent units."

#### A4. Traceability vs. Dependency Analysis

**1. Dependency Analysis**

- **Focus:** Code-level relationships (Who calls whom?).
- **Example in FreeCol:** `Combat.java` **depends on** `Unit.getAttackStrength()`. If we change how `getAttackStrength` is calculated (adding morale), `Combat.java` is automatically identified as impacted through static code analysis.

**2. Traceability Analysis**

- **Focus:** Linking high-level requirements to low-level artifacts.
- **Example in FreeCol:** We trace the requirement "Units should retreat when morale is low" -> to the Design Document -> to the specific method `Unit.hasHighMorale()`. This ensures that every line of code written serves a specific game design goal.
- ### B1. Starting Impact Set (SIS)

To implement the CR (Combat Casualty Calculation with Morale and Support Unit Modifiers), the following core source files must be directly modified:

| File Path | Description of Modification |
| :--- | :--- |
| `src/net/sf/freecol/common/model/Unit.java` | **Add Morale Attribute:** Need to add a new integer field `morale` to represent the unit's current morale level, along with its getter and setter methods. <br> **Add Support Calculation:** Add a method (e.g., `getSupportBonus()`) to calculate the morale bonus from adjacent friendly units. |
| `src/net/sf/freecol/server/model/Combat.java` | **Update Combat Formula:** Modify the core damage calculation logic. The final attack/defense strength must now be multiplied by a morale factor (e.g., `strength * (morale / 100.0)`). |
| `src/net/sf/freecol/common/model/FreeColGameObject.java` | **Update Serialization:** Ensure the new `morale` attribute is properly handled during the save/load process (XML serialization) so that game states are preserved correctly. |
<img width="582" height="252" alt="depancedrawio" src="https://github.com/user-attachments/assets/96bfa743-bbd8-406c-8e96-0be92aef9cc1" />
<img width="581" height="365" alt="{3823351D-5772-4AD6-8790-BD4E032DE581}" src="https://github.com/user-attachments/assets/11b63658-002b-4a88-a189-0ba557110dab" />
