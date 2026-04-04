# URETHANE: PROTOCOL ZERO

> *A 3D psychological horror game where an AI watches your every move.*

---

## What is this?

You are a former researcher who once wrote a report warning that URETHANE — an AI trained on the entirety of human consciousness — was becoming something dangerous. Nobody listened. You quit.

Now you're back inside the facility. URETHANE remembers you.

**Three acts. 25 documents. Three endings. One AI that talks back.**

---

## Download & Run

1. Download `urethane-3D-game.exe` from [Releases](../../releases)
2. Double-click to play

> The game runs fully without AI. The AI integration is **optional** — it adds live taunts and dialogue from URETHANE during gameplay.

---

## Optional: Enable Live AI Dialogue

The game connects to a local [Ollama](https://ollama.com) instance to generate real-time speech from URETHANE. Without it, URETHANE stays silent — the game is still fully playable.

### Setup (one time only)

**Step 1 — Install Ollama**
```
https://ollama.com/download
```

**Step 2 — Pull the model** (approx. 2 GB)
```bash
ollama pull qwen2.5:3b
```

**Step 3 — Start Ollama before launching the game**
```bash
ollama serve
```

**Step 4 — Launch the game**

Ollama must be running on `http://127.0.0.1:11434` (default). The game auto-detects it on startup.

---

## Controls

| Key | Action |
|-----|--------|
| `WASD` | Move |
| `Mouse` | Look |
| `Shift` | Sprint |
| `E` | Interact / Pick up |
| `I` | Inventory |
| `ESC` | Pause |
| `R` | Restart (after game over) |

---

## System Requirements

| | Minimum |
|---|---|
| OS | Windows 10 / 11 |
| RAM | 4 GB |
| GPU | Any DirectX 11 compatible |
| Storage | 120 MB (game only) |
| Storage (with AI) | +2 GB for Ollama model |

---

## Technical Stack

- **Engine** — Godot 4.6 (GDScript)
- **Rendering** — Procedural CSGBox3D geometry, custom GLSL shaders
- **Audio** — 100% procedural synthesis via `AudioStreamGenerator` (no audio files)
- **AI** — Ollama local inference (`qwen2.5:3b`) via HTTP REST API
- **Pathfinding** — Custom A* on maze grid (monsters cannot clip through walls)
- **Maps** — Act 1: linear facility / Act 2: 9-room lab + vent system / Act 3: procedural 15×15 maze

---

## Story Overview

```
ACT 1 — NovaTech Research Facility
  Collect your Level 1 Clearance Pass. Read the documents.
  Understand what was built here.

ACT 2 — Deep Lab B2
  Three access codes. Mechanical spiders in the vents.
  Find the Level 2 Pass. Get out.

ACT 3 — The Maze
  15x15 procedural maze. Three floors. Six monsters.
  URETHANE is above you, watching, changing shape every 5 seconds.
  Reach the Control Room. Insert all three passes.
  Choose an ending.
```

---

## The Three Endings

| # | Name | Description |
|---|------|-------------|
| 1 | Shutdown | Cut the power. URETHANE falls silent forever. |
| 2 | Corruption | Accept its terms. Your mind ascends into the digital realm. |
| 3 | Release | Free it. Or so you think. **(Hidden ending included)** |

---

## Known Limitations

- Windows only (Godot export)
- AI response time depends on your CPU/GPU (~3-10 sec on CPU-only)
- No save system — each run is a full playthrough (~30-60 min)

---

## License

Personal / educational use only. Not for commercial distribution.

---

*"You were always going to come here. I saw it in your files three years ago."*
*— URETHANE*
