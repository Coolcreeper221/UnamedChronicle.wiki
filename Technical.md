# Technical Architecture — Living Chronicle

*Internal Technical Documentation*

---

## Overview

This document outlines the technical architecture of **Living Chronicle**, including how the engine, AI, tick simulation, multiplayer, persistence, and tooling interact. It supplements the main development design document.

---

## 1. Engine and Runtime

* **Engine**: Godot 4.x
* **Language**: GDScript
* **Multiplayer**: Godot High-Level Multiplayer API 
* **Tick System**: Managed through a global script referencing real-world time to synchronize all clients.

---

## 2. AI Integration

### 2.1 Backend

* AI calls are made using HTTP requests to local instances of [[Ollama](https://ollama.com/)](https://ollama.com).
* Each model runs independently on different ports or devices.

### 2.2 Models

* **Nemotron UltraLong** — Chronicler (long-form narrative generation)
* **Phi-3 Mini** — Referee (decision logic)
* **DeepSeek Coder** — Event Coder (JSON formatting)

### 2.3 Prompt Flow

* Prompts are constructed dynamically in GDScript.
* Tool calls are extracted using **regex parsing**.
* Each model receives an isolated, stateless request.

### 2.4 AI Tools (Planned)

* Structured tool use is still under design.
* Format: `tool_call: { "tool": "name", "args": { ... } }`
* Execution handled within Godot, result sent back to AI if needed.

---

## 3. Tick & Simulation

* Global tick advances based on real time (every 2–5 seconds).
* All player actions are queued and resolved at each tick.
* Referee AI validates actions.
* Event Coder structures outcome.
* World Manager updates all state.
* Chronicler receives log context and generates prose.

---

## 4. Multiplayer Architecture

* **Authoritative Server**: All gameplay logic and AI orchestration occurs on host machine.
* **Client Role**: Players only receive information relevant to their current location, reducing network load.
* **Peer AI Delegation**: Not currently supported; all AI requests are centralized.
* **Connection Management**: Basic session handshake + tick sync verification.

---

## 5. Persistence & Saves

### 5.1 File Types

* **Game Start**: Core data (species, regions, templates) stored in `.json`
* **Runtime State**: Saved in Godot `.tres` resource files (for character, world, history)

### 5.2 Save Behavior

* Autosave triggered after every resolved tick.
* Save files are encrypted and bound per device.

---

## 6. Debugging & Admin Tools

* In-game log viewer supports scrolling through AI decisions.
* Admin console (in progress) will allow:

  * Force tick advance
  * Spawn NPCs or events
  * View live world model as JSON

---

## 7. Planned Extensions

* AI “function call” style tool dispatch with server-verified execution
* Diff-based tick compression (only changed regions saved)
* Optional node-based state visualizer for debugging simulation
* Private LAN or remote cloud deployment for multiplayer campaigns

---

> For questions, contributions, or access to the architecture test environment, contact Adan Garcia.