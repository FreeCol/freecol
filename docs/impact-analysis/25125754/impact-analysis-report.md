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
