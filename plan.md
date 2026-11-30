# CASEFILE: The Midnight Archive — Plan (Unity Version)

A 2.5D top-down mystery & psychological-horror detective game built in **Unity (URP)** with **C#**,
**in-engine ML** (ModernBERT + RL policies via **Unity Sentis** ONNX), and an offline **Python**
pipeline for model training and procedural mystery generation.

---

## 1. Why Unity (2.5D + Sentis)

- **In-engine ML with zero backend:** **Unity Sentis** runs exported ONNX models (ModernBERT tone/NLI and RL policies)
  natively inside the game on GPU or CPU—no Python server, no PyInstaller bundle, and full offline play.
- **2.5D horror atmosphere out of the box:** URP `SpotLight` shadows for the flashlight, exponential fog, and
  Volume post-processing (film grain, vignette, chromatic aberration, bloom) with real-time editor iteration.
- **Built-in game tooling:** Scene Editor, ProBuilder/Tilemap/NavMesh, Physics/CharacterController, AudioMixer,
  and **UI Toolkit (UXML/USS)** + TextMeshPro for the text-heavy journal, dialogue, and investigation board.
- **Cross-platform builds:** Windows, Linux, macOS (and optional WebGL) from one codebase.

**Gameplay is 2D, rendering is 3D:** the player moves on the X/Z plane, viewed by an orthographic
(or slightly tilted perspective) Cinemachine camera from above.

---

## 2. Tech Stack

| Layer | Choice |
|---|---|
| Engine / language | Unity 6 (or 2022.3 LTS) + C# |
| Render pipeline | Universal Render Pipeline (URP) — 3D/2.5D (`SpotLight` shadows, `Fog`, URP Volume post-FX) |
| Camera & movement | Cinemachine (orthographic / tilted follow), `CharacterController` + Physics / `NavMeshAgent` for NPCs |
| Levels & assets | ProBuilder greyboxing → Blender FBX/GLB low-poly rooms & props |
| UI | **UI Toolkit** (UXML/USS for journal, investigation board drag/drop, theory input) + TextMeshPro |
| State & architecture | Plain C# `GameState` / `CaseStore` + `ScriptableObject` / C# events (decoupled from MonoBehaviours) |
| Audio | Unity `AudioSource` (3D spatialized footsteps, whispers) + `AudioMixer` snapshots |
| ML inference | **Unity Sentis** (`com.unity.sentis`) running quantized ONNX models asynchronously via `Worker` |
| Saves | JSON in `Application.persistentDataPath` |
| Offline ML & casegen | Python: ModernBERT training/eval, RL training, ONNX export, case generation + logic solver |
| Optional backend | One lightweight serverless proxy (Cloudflare Worker / Vercel) for live LLM dialogue |

---

## 3. Architecture

```mermaid
flowchart LR
  subgraph Unity["Unity Client (C#)"]
    R["URP Renderer & Scene<br/>(lights, camera, player, NPCs)"]
    G["Game Systems<br/>(interaction, dialogue, stress/trust, gossip)"]
    S["GameState Store<br/>(evidence, claims, knowledge graph)"]
    UI["UI Toolkit<br/>(dialogue, journal, board, theory)"]
    M["Unity Sentis Worker<br/>(ModernBERT tone/NLI, RL policies)"]
    C["StreamingAssets<br/>(ONNX models + Case JSON)"]
  end
  P["Python Tooling (offline)<br/>train, eval, ONNX export, case gen + solver"]
  L["Serverless LLM Proxy (optional)"]

  R <--> G
  G <--> S
  UI <--> S
  UI --> M --> S
  C --> M
  C --> S
  P -. "ONNX models + case JSON" .-> C
  UI -. "optional dialogue requests" .-> L
```

**Backend need:** none for core gameplay. Everything—including NLI, tone classification, and RL—runs locally
inside Unity. The only optional server piece is a tiny LLM proxy (to keep the API key secret) if live LLM
dialogue is enabled; otherwise, dialogue comes from pre-generated case templates.

---

## 4. Project Structure

```
CaseFile/
├── unity_client/                     # Unity project
│   ├── Assets/
│   │   ├── Scenes/                   # Title, ArchiveRoom, Mansion wings
│   │   ├── Scripts/
│   │   │   ├── Core/                 # GameLoop, EventBus, SaveSystem
│   │   │   ├── Player/               # PlayerController, FlashlightController
│   │   │   ├── World/                # Interactable, EvidencePickup, RoomLighting
│   │   │   ├── NPC/                  # NpcController, DialogueRunner
│   │   │   ├── Systems/              # StressTrust, GossipGraph, BluffChecker, TheoryEvaluator
│   │   │   ├── ML/                   # SentisRunner, Tokenizer, ToneModel, NliModel, RlPolicy
│   │   │   ├── Case/                 # CaseSchema, CaseLoader, ClaimRecord
│   │   │   └── UI/                   # JournalUI, BoardUI, DialogueUI, TheoryUI (UXML/USS)
│   │   ├── Prefabs/
│   │   ├── Materials/
│   │   ├── Audio/
│   │   └── StreamingAssets/
│   │       ├── Models/               # Quantized ONNX models (Sentis)
│   │       └── Cases/                # Verified procedural Case JSONs
│   ├── Packages/
│   └── ProjectSettings/
├── ml/                               # Python (offline): training, eval, ONNX export
│   ├── datasets/
│   ├── train_tone.py
│   ├── train_nli.py
│   ├── train_rl.py
│   ├── export_onnx.py
│   └── eval/
├── casegen/                          # Python (offline): multi-crime generator + logic solver
├── serverless/                       # optional LLM dialogue proxy
└── godot_client/                     # legacy prototype (archived)
```

---

## 5. Innovations (Core Mechanics)

- **You prove your theory in your own words.** No multiple-choice accusation at the end. The player writes their theory:
  "The butler poisoned the tea because he was being blackmailed." NLI checks each claim against the real solution and the
  evidence the player has found. The game can respond with something like "Your motive is right, but you can't prove the means yet."
  - *Impl:* split the theory into claims (`culprit / crime_type / target / means / motive`), then run Sentis NLI for each claim
    against the solution facts and discovered evidence → `correct / unsupported / contradicted` for each slot.

- **Characters gossip.** If you tell suspect A about the glove you found, suspect B may hear about it later and change their story.
  The order you question people in becomes a strategy.
  - *Impl:* knowledge graph `who knows what, learned from whom, when`. Between scenes, gossip spreads facts along
    relationship edges (driven by probabilities or the RL cover-up policy).

- **A new mystery every playthrough.** Generate the case itself (crime type, culprit, motive, timeline, who knows what), and run a
  logic solver to prove it has exactly one solvable answer. Prose/dialogue is layered on top, so the logic never breaks.
  - *Impl:* generate and verify cases offline in Python (`casegen/` using Z3 or OR-Tools CP-SAT), then ship verified Case JSONs
    in `Assets/StreamingAssets/Cases/`.

- **Contradictions you can catch.** Each suspect keeps a record of what they've claimed. Liars have to stay consistent with their
  lie, but they can slip when stressed. The player catches them by pointing out conflicts: "You said you were in the pantry, but
  the cook says it was locked."
  → An encoder model fine-tuned for NLI (ModernBERT) checks this. This is Ace Attorney's "present evidence" mechanic, but with free text.
  - *Impl:* the player drags two journal entries (statement + statement/evidence) onto each other on the UI Toolkit board → Sentis NLI.

- **How you ask matters.** ModernBERT classifies your tone (accusatory, empathetic, flattering, threatening), not just your
  question. Each character reacts differently:
  - The nervous maid shuts down if you're aggressive.
  - The arrogant lord slips up if you flatter him.

  Stress builds over the conversation, and at high stress characters let things slip. Interrogation becomes a skill.
  - *Impl:* tone label + confidence for each player line → updates stress/trust and feeds the suspect's RL tactic policy.

- **You can bluff.** "Your wife already told me everything." The character checks this against what they actually know about the
  wife. If she really could have told you, they might crack. If the bluff is impossible, they catch you, and lose trust in you.
  - *Impl:* detect a bluff (intent classifier / pattern), then query the knowledge graph: could the source know this fact,
    and has the player talked to them?

---

## 6. In-Engine ML Plan (Unity Sentis)

| Model | Base | Task | Target size (quantized) |
|---|---|---|---|
| Tone classifier | ModernBERT-base (or distilled encoder) | 4–6 class tone | ~50–150 MB |
| NLI | ModernBERT-base fine-tuned on MNLI/ANLI + custom mystery pairs | entail / neutral / contradict | ~100–150 MB |
| RL policies | Small MLPs (interrogation, gossip, detective QA) | discrete tactic selection | < 50 KB |

- **Tokenizer in C#:** implement WordPiece/BPE tokenizer in `Assets/Scripts/ML/Tokenizer.cs` loading `vocab.json` / `tokenizer.json`
  from `StreamingAssets/Models/`.
- **Non-blocking inference:** step `Sentis.Worker` with `Schedule()` / sliced execution across frames (or background async readback)
  so the frame rate never hitches; show a subtle "thinking…" state in the dialogue UI.
- **Backend:** `BackendType.GPUCompute` by default, with automatic fallback to `BackendType.CPU` (Burst) on older hardware.
- **Training and eval stay in Python:** labeled datasets in `ml/datasets/`, accuracy/F1 reports, export with
  `optimum` → ONNX → Sentis-compatible opset + int8/fp16 quantization → `unity_client/Assets/StreamingAssets/Models/`.

---

## 7. Dialogue Strategy

1. **Default (no server):** pre-generated, slot-filled dialogue lines for each case template (generated offline with an LLM).
2. **Optional live mode:** a serverless LLM proxy writes responses, constrained by the case facts + the suspect's claim record
   + stress state + RL tactic (the LLM never decides the facts, it only phrases them).
3. Every claim a suspect makes is written to their claim record so NLI contradiction checks work in both modes.

---

## 8. Dynamic Story Generation & Logic Solver

Separate **Logic (the truth graph)** from **Story (the prose)**. A constraint solver (Z3 or OR-Tools CP-SAT) in `casegen/` generates the mystery structure and mathematically proves it has **exactly one solvable answer**.

1. **Solver variables:** `crime_type`, `culprit` (plus optional `accomplice`), `target` (victim, vault, document, or room), `crime_room`, `crime_time`, `means`, `motive`, `loc[suspect, time]`, `locked[room, time]`, `evidence[clue]`, and `knows[suspect, fact]`.
2. **World & mystery constraints:**
   - *Opportunity:* `loc[culprit, crime_time] == crime_room`.
   - *Means access:* the culprit must visit the room holding `means` at or before `crime_time`.
   - *Witnesses & locks:* suspects in the same room at the same time observe each other; locked rooms block movement without a key.
   - *Lies & red herrings:* the culprit lies about their `loc` at `crime_time`; optionally 1 innocent suspect lies about an unrelated secret so not every lie points at the culprit.
3. **Multi-crime templates (same engine, swapped constraints):**
   - *Murder:* `target` is a person; victim cannot testify after `crime_time`.
   - *Robbery / Heist:* `target` is a guarded/locked item; forced entry or disabled lock; supports 2-person jobs (distraction + grab) and hiding the stolen item.
   - *Theft / Espionage:* quiet entry with no body; everyone remains alive to lie; culprit hides possession.
   - *Blackmail / Forgery:* no physical weapon; trail consists of letters, forged records, and who learned a secret at `t1` (heavy on bluffing and contradictions).
   - *Arson / Sabotage:* timed fuse/accelerant; can destroy or block evidence if investigated too late.
4. **One shared universe:**
   - All cases take place in the same persistent world (the Archive and its surrounding estate/factions) with a **recurring cast** and carry-over relationships.
   - Past cases can feed into future ones (e.g., a theft in Case #1 becomes the motive or means for a murder in Case #2).
   - ModernBERT NLI validates the final written theory across `(culprit, crime_type, target, means, motive)` regardless of crime type.
5. **Unique-solution verification:**
   - Solve for a valid ground-truth world `W`.
   - Extract only the **observable clues** (physical evidence + honest witness observations + detectable lies).
   - Query the solver: *"Given only these observable clues, does any alternative `(culprit, crime_type, target, means, motive)` exist?"*
   - If ambiguous, add another clue/observation from `W` and re-check until the alternative query returns `UNSAT` (unique solution proven).
6. **Structured Case JSON:** export atomic `facts`, `claims`, `knows`, and `solution` into `unity_client/Assets/StreamingAssets/Cases/`. These atomic propositions feed directly into Sentis NLI, gossip, and bluff checks.
7. **Story layering:** templates or an LLM (offline or via the optional proxy) render atmospheric dialogue and clue descriptions on top of the verified JSON—the prose layer never invents or alters facts.

---

## 9. Reinforcement Learning (RL) Plan

RL controls **high-level character tactics and balancing**, never raw case facts or NLI truth checks.

1. **Suspect Interrogation Policy (replaces static reaction matrix):**
   - *Goal:* suspects try to keep their secret hidden without contradicting their `claim_record`.
   - *State:* `stress`, `trust`, `player_tone`, topic sensitivity, evidence known to the suspect, prior claims, turn count.
   - *Actions (dialogue tactics):* `deny_firmly`, `deflect`, `partial_truth`, `blame_other_suspect`, `play_victim`, `stall`, `crack_and_confess`.
   - *Reward:* `+` hiding secrets and preserving trust; `−` contradicting prior claims (NLI-checked) or involuntarily slipping under high stress.
   - The chosen tactic is phrased by the template/LLM layer.
2. **Strategic Gossip & Cover-Up (between scenes):**
   - Culprit/accomplices run a lightweight policy to choose `warn(suspect, fact)`, `coordinate_alibi`, `frame(suspect)`, or `stay_quiet` based on what the player has already uncovered.
3. **Offline RL Detective (automated QA + optional Rival NPC):**
   - Wrap the headless case state in a Python Gymnasium environment and train an RL Detective (PPO) to question suspects, pick tones, bluff, and present contradictions.
   - *QA use:* filter generated cases in `casegen/` by turns-to-solve so cases are neither trivial (< 3 turns) nor dead-ends.
   - *Gameplay use:* optionally ship the policy as a Rival Detective NPC (`NavMeshAgent`) racing the player.
4. **In-engine deployment:** train offline in Python (`ml/` + `casegen/`); export small MLP policies (< 50 KB ONNX) to run in Unity Sentis, or use lightweight online contextual bandits in C# for mid-run adaptation.

---

## 10. Roadmap

| Phase | Goal | Key deliverables |
|---|---|---|
| **0. Setup** | Scaffold | `unity_client/` (Unity URP + Sentis + UI Toolkit), folder structure, archive `godot_client/` |
| **1. Walkable room** | Feel | Cinemachine ortho/tilted camera, WASD `CharacterController`, archive room ProBuilder greybox |
| **2. Atmosphere** | Horror | Flashlight `SpotLight` + shadows, URP fog, lamp flicker, Volume post-FX, 3D audio |
| **3. Interaction** | Investigate | Interactables, evidence pickups, UI Toolkit journal, JSON save/load |
| **4. NPCs + dialogue** | Interrogate | NPC `NavMeshAgent`s, dialogue UI, free-text input, claim records, scripted case #1 |
| **5. ML in Unity** | Smart | C# tokenizer + Sentis runner, tone classifier → stress/trust, NLI contradiction checks |
| **6. Board + theory** | Deduce | UI Toolkit investigation board (drag/connect), present-evidence, written theory scored by NLI |
| **7. Gossip + bluff** | Strategy | Knowledge graph, gossip ticks, bluff detection + validation |
| **8. Case gen + RL** | Replay | Python multi-crime generator + solver, shared-universe state, RL policies & QA playtester |
| **9. Optional LLM** | Polish | Serverless proxy, live dialogue mode, rate limiting |
| **10. Ship** | Release | Desktop builds (Windows/Linux/macOS), Sentis perf pass, optional WebGL build |

---

## 11. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Sentis ONNX op compatibility | Test ModernBERT export early with `unity-sentis` supported opset; distill to a smaller encoder if needed |
| Frame drops during inference | Slice `Sentis.Worker` execution across frames; run only on player submit/drag events, never per-frame |
| Build size too large | Quantize ONNX models (int8/fp16) and share one multi-head encoder for tone + NLI if needed |
| NLI misjudges free text | Custom mystery-domain fine-tuning data, confidence thresholds, "unclear — rephrase?" fallback |
| LLM breaks case logic | LLM only phrases facts from structured solver JSON; it never invents facts |
