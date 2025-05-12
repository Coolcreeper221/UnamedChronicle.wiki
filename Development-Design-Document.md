# Living Chronicle — Development Design Document

*Version: Prototype Phase — Internal Reference Only*

---

## 1. Project Summary

**Living Chronicle** (working title) is a text-based multiplayer roleplaying game where players inhabit a persistent, region-based world simulated and narrated by AI. Players submit freeform actions. These actions are validated, resolved, and then novelized — creating a collaborative, growing chronicle of events. The focus is on storytelling, persistence, and emergent world simulation, not visuals.

---

## 2. Game Structure

### 2.1 Global World

* The world is a single shared simulation — roughly the size of South America.
* Region-based structure: distinct named areas connected via travel paths.
* Players can travel without restriction (unless dictated by story events).
* Background simulation handles non-player events (weather, NPC travel, skirmishes).

### 2.2 Tick-Based System

* Time advances in synchronized ticks (\~every 2–5 seconds).
* Each tick processes all queued player actions.
* Simulation logic, AI calls, and narrative generation occur between ticks.

### 2.3 Key Systems

* **Referee AI**: Evaluates if a player’s action is possible and fair.
* **World Manager**: Updates game state and applies consequences.
* **Event Coder**: Converts results into structured JSON.
* **Chronicler AI**: Writes immersive prose for each character and global log.

---

## 3. Characters & Stats

### 3.1 Character Creation

* Freeform creation based on species (elf, dwarf, human, etc.).
* No predefined classes — players build unique capabilities via traits.

### 3.2 Stats (inherited from base `CharacterStats`):

* Health (0–10): Death at 0, coma state below 1.
* Energy & Mana: Used for physical and magical actions.
* Attributes (0–20, avg 10): Strength, Agility, Intelligence, etc.
* Skills: Stealth, Melee, Persuasion, etc.
* Status: Current location, affiliations, conditions (e.g. wounded).

### 3.3 Death

* Permadeath is enabled.
* Characters may be revived **only by other characters** using story-appropriate methods.

---

## 4. Multiplayer Model

### 4.1 Architecture

* Single app with `[Host Server]` / `[Join Game]` toggle.
* Future split into `client.godot` and `server.godot` for optimization.

### 4.2 Player Interaction

* Players can exist in separate locations or cross paths.
* Interactions (combat, diplomacy, trade) must be mutually triggered.
* Offline players are simulated passively but protected from major events.

---

## 5. AI Integration (Non-Technical)

### 5.1 Model Roles

* **Nemotron UltraLong**: Writes the chronicle (per-character and global).
* **Phi-3 Mini**: Referee logic — validates plausibility and fairness.
* **DeepSeek Coder**: Structures event output in JSON.

### 5.2 Consistency

* Referee is **deterministic** — identical actions should yield consistent results.
* Each AI model is isolated; no shared memory.
* Tool calls enable structured behavior (e.g. dice rolls, stat checks).

### 5.3 Chronicler Output

* Every action produces:

  * A **character-facing story paragraph**
  * A **global chronicle summary**
* Narratives evolve with context — tone may vary by faction, world state, or player profile.

---

## 6. Save & Persistence

* Full world state saved as JSON.
* Logs include:

  * Tick-based event records
  * Character profiles
  * Regional summaries
  * AI-generated narration
* Autosaves occur after every resolved tick.

---

## 7. Future Features (Planned)

* World template swapping (load different regions/stories)
* Export complete campaigns to PDF or markdown
* Support dynamic player-triggered story arcs (divine events, plagues, uprisings)
* Optional AI-generated player-to-player messaging for inactive characters
* Limited modding or scenario extension tools (TBD)

---

## 8. Technical Implementation (See: /docs/architecture.md)

**Note**: All engine, API, AI tooling, and prompt structure details are documented separately.

* Engine: Godot 4.x (GDScript)
* AI: Local models via Ollama HTTP API


---

> “You don’t just play a hero. You become a chapter in a living book.”
