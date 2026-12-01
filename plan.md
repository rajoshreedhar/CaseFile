# CASEFILE: The Midnight Archive — Plan (Three.js + Client ML + Hugging Face LLM)

A 2.5D top-down mystery & psychological-horror detective game built in **Three.js + TypeScript**,
with **client-side in-browser ML** (quantized ModernBERT + RL policies via **ONNX Runtime Web / Transformers.js** in a Web Worker),
**fine-tuned LLM dialogue inference hosted on Hugging Face**, and an offline **Python** pipeline for model training and procedural mystery generation.

---

## 1. Why Three.js + Client ML + Hugging Face

- **Zero-install web play:** Runs directly in the browser with **Three.js** (WebGL2/WebGPU), **React/TypeScript** UI overlays, and static hosting (Vercel / Cloudflare Pages / GitHub Pages).
- **Client-side RL & ModernBERT:** Quantized **RL policies** (`< 50 KB` ONNX) and **ModernBERT** (`int8`/`q4` ONNX) run locally in a **Web Worker** via `onnxruntime-web` / `@huggingface/transformers`, cached in IndexedDB—zero per-request server cost for tone classification, NLI contradiction checks, theory validation, and suspect tactics.
- **Fine-tuned LLM on Hugging Face:** Live constrained dialogue phrasing is served from our fine-tuned LLM hosted on **Hugging Face** (Hugging Face Inference Endpoints / Space API), with pre-generated template dialogue as an instant offline fallback.
- **2.5D horror atmosphere:** Three.js `SpotLight` shadows for the flashlight, `FogExp2`, tilted/orthographic camera, GLB rooms from Blender, and `EffectComposer` post-processing (film grain, vignette, chromatic aberration, bloom).
- **HTML/CSS/React UI advantage:** Detective games are UI-heavy (journal, drag-and-drop investigation board, free-text interrogation, theory builder). Layering React + CSS/Tailwind over the Three.js `<canvas>` is fast, responsive, and accessible.

**Gameplay is 2D, rendering is 3D:** the player moves on the X/Z plane, viewed by an orthographic (or slightly tilted perspective) Three.js camera from above.

---

## 2. Tech Stack

| Layer | Choice |
|---|---|
| Frontend / Engine | **Three.js** + **TypeScript** + **Vite** + **React** |
| Rendering & Post-FX | Three.js WebGLRenderer (`PCFSoftShadowMap`, `SpotLight` flashlight, `FogExp2`, `EffectComposer` / `postprocessing`) |
| Camera & Movement | Orthographic / tilted `PerspectiveCamera`, XZ circle/AABB collision, lightweight grid A* pathfinding for NPCs |
| Levels & Assets | Blender low-poly rooms & props exported as `.glb` (`GLTFLoader`) |
| UI | **React + CSS/Tailwind** overlay (dialogue, journal, investigation board drag/connect, theory input) |
| State & Architecture | Plain TypeScript `GameState` / `CaseStore` + event bus (decoupled from Three.js scene objects) |
| Audio | Web Audio API / Three.js `AudioListener` & `PositionalAudio` (footsteps, whispers, ambient drone) |
| Client-Side ML | **`onnxruntime-web` + `@huggingface/transformers`** inside a **Web Worker** (quantized ModernBERT tone/NLI + RL MLP policies) |
| LLM Inference | **Fine-tuned LLM hosted on Hugging Face** (HF Inference / Space FastAPI endpoint, streamed via SSE/fetch; optional thin auth proxy) |
| Saves | `localStorage` / `IndexedDB` JSON persistence |
| Offline ML & Casegen | Python: ModernBERT training/eval, RL training, ONNX export & quantization, Z3/OR-Tools case generator + logic solver |

---

## 3. Architecture

```mermaid
flowchart LR
  subgraph Browser["Browser Client (Three.js + TypeScript + React)"]
    R["Three.js Scene & Renderer<br/>(SpotLight, FogExp2, Post-FX, GLB rooms, NPCs)"]
    G["Game Systems<br/>(interaction, dialogue, stress/trust, gossip, bluff)"]
    S["GameState Store<br/>(evidence, claims, knowledge graph, saves)"]
    UI["React UI Overlay<br/>(dialogue, journal, investigation board, theory)"]
    W["ML Web Worker<br/>(onnxruntime-web / Transformers.js:<br/>ModernBERT tone/NLI + RL policies)"]
    A["Static Assets<br/>(Quantized ONNX models + Case JSONs)"]
  end
  HF["Hugging Face<br/>(Fine-Tuned LLM Inference API / Space)"]
  P["Python Tooling (offline)<br/>train, eval, ONNX quantize, casegen + Z3 solver"]

  R <--> G
  G <--> S
  UI <--> S
  UI --> W --> S
  A --> W
  A --> S
  P -. "ONNX models + Case JSONs" .-> A
  P -. "Fine-tuned weights" .-> HF
  UI -. "Dialogue phrasing (facts + RL tactic)" .-> HF
```

**Backend need:** minimal. Tone classification, NLI contradiction/theory checks, and RL suspect tactics all run **locally in the user's browser** inside a Web Worker. Only live LLM dialogue phrasing calls the **Hugging Face** endpoint (with pre-generated template dialogue as a built-in fallback).

---

## 4. Project Structure

```text
CaseFile/
├── web_client/                       # Three.js + TypeScript + React (Vite)
│   ├── public/
│   │   ├── models/                   # Quantized ONNX models (ModernBERT tone/NLI, RL MLPs) + tokenizer
│   │   ├── cases/                    # Verified procedural Case JSONs
│   │   ├── assets/                   # GLB rooms/props, textures, audio
│   │   └── ...
│   └── src/
│       ├── core/                     # GameLoop, EventBus, SaveSystem (IndexedDB/localStorage)
│       ├── scene/                    # ThreeRenderer, CameraRig, Flashlight, RoomLighting, PostFX
│       ├── player/                   # PlayerController, Collision, InteractionRaycaster
│       ├── npc/                      # NpcAgent, GridPathfinder, DialogueRunner
│       ├── systems/                  # StressTrust, GossipGraph, BluffChecker, TheoryEvaluator
│       ├── ml/                       # MlWorkerClient, ml.worker.ts (onnxruntime-web / Transformers.js)
│       ├── llm/                      # HuggingFaceClient, PromptBuilder, TemplateFallback
│       ├── case/                     # CaseSchema, CaseLoader, ClaimRecord
│       └── ui/                       # JournalUI, BoardUI, DialogueUI, TheoryUI (React)
├── ml/                               # Python (offline): training, eval, ONNX export & quantization
│   ├── datasets/
│   ├── eval/
│   ├── train_tone.py
│   ├── train_nli.py
│   ├── train_rl.py
│   ├── train_llm.py                  # QLoRA fine-tuning + push to Hugging Face Hub
│   └── export_onnx.py                # Eager-attention ONNX export + int8/q4 quantization
├── casegen/                          # Python (offline): multi-crime generator + Z3/OR-Tools solver
│   ├── templates/
│   └── verifier/
├── hf_llm_service/                   # Hugging Face Space / Inference wrapper for fine-tuned LLM
└── godot_client/                     # Legacy prototype (archived — do not add new features)
```

---

## 5. Innovations (Core Mechanics)

- **You prove your theory in your own words.** No multiple-choice accusation at the end. The player writes their theory:
  *"The butler poisoned the tea because he was being blackmailed."* NLI checks each claim against the real solution and the
  evidence the player has found. The game can respond with something like *"Your motive is right, but you can't prove the means yet."*
  - *Impl:* split the theory into claims (`culprit / crime_type / target / means / motive`), then run the in-browser ModernBERT NLI model in the Web Worker against the solution facts and discovered evidence → `correct / unsupported / contradicted` for each slot.

- **Characters gossip.** If you tell suspect A about the glove you found, suspect B may hear about it later and change their story.
  The order you question people in becomes a strategy.
  - *Impl:* knowledge graph `who knows what, learned from whom, when`. Between scenes, gossip spreads facts along
    relationship edges (driven by probabilities or the client-side RL cover-up policy).

- **A new mystery every playthrough.** Generate the case itself (crime type, culprit, motive, timeline, who knows what), and run a
  logic solver to prove it has exactly one solvable answer. Prose/dialogue is layered on top, so the logic never breaks.
  - *Impl:* generate and verify cases offline in Python (`casegen/` using Z3 or OR-Tools CP-SAT), then ship verified Case JSONs
    in `web_client/public/cases/`.

- **Contradictions you can catch.** Each suspect keeps a record of what they've claimed. Liars have to stay consistent with their
  lie, but they can slip when stressed. The player catches them by pointing out conflicts: *"You said you were in the pantry, but
  the cook says it was locked."*
  → ModernBERT fine-tuned for NLI checks this locally in the browser. This is Ace Attorney's "present evidence" mechanic, but with free text.
  - *Impl:* the player drags two journal entries (statement + statement/evidence) onto each other on the React investigation board → ML Web Worker NLI.

- **How you ask matters.** ModernBERT classifies your tone (accusatory, empathetic, flattering, threatening), not just your
  question. Each character reacts differently:
  - The nervous maid shuts down if you're aggressive.
  - The arrogant lord slips up if you flatter him.

  Stress builds over the conversation, and at high stress characters let things slip. Interrogation becomes a skill.
  - *Impl:* tone label + confidence for each player line → updates stress/trust and feeds the suspect's client-side RL tactic policy.

- **You can bluff.** *"Your wife already told me everything."* The character checks this against what they actually know about the
  wife. If she really could have told you, they might crack. If the bluff is impossible, they catch you, and lose trust in you.
  - *Impl:* detect a bluff (intent classifier / pattern), then query the knowledge graph: could the source know this fact,
    and has the player talked to them?

---

## 6. Client-Side ML Plan (`onnxruntime-web` / `Transformers.js`)

| Model | Base | Task | Target size (quantized) |
|---|---|---|---|
| Tone classifier | ModernBERT-base (or distilled encoder) | 4–6 class tone | ~50–120 MB (`int8`/`q4`) |
| NLI | ModernBERT-base fine-tuned on MNLI/ANLI + custom mystery pairs | entail / neutral / contradict | ~80–150 MB (`int8`/`q4`) |
| RL policies | Small MLPs (interrogation, gossip, detective QA) | discrete tactic selection | < 50 KB |

- **Web Worker isolation:** All ONNX sessions (`onnxruntime-web` with `webgpu` backend and automatic `wasm` fallback) run inside `src/ml/ml.worker.ts` so the Three.js `requestAnimationFrame` loop never drops frames.
- **Browser caching:** Models are fetched once from `public/models/` (or HF Hub CDN) and cached in IndexedDB / Cache API.
- **Eager-attention ONNX export:** Because ModernBERT uses RoPE, GeGLU, and FlashAttention/unpadding in PyTorch, `ml/export_onnx.py` exports with **standard eager attention** before `int8`/`q4` quantization and validates WebGPU/WASM parity.
- **Training & eval stay in Python:** Labeled datasets in `ml/datasets/`, accuracy/F1 reports in `ml/eval/`, exported to `web_client/public/models/`.

---

## 7. Dialogue Strategy (Hugging Face Fine-Tuned LLM)

1. **Primary live mode (Hugging Face):** The client sends a constrained prompt (verified `case_facts`, suspect's `claim_record`, current `stress`/`trust`, and the **RL-chosen tactic**) to the fine-tuned LLM hosted in `hf_llm_service/` on **Hugging Face**.
2. **Strict fact boundary:** The LLM *never* invents or alters facts—it only phrases the tactic and facts chosen by the game state and RL policy, using structured/constrained output.
3. **Offline / rate-limit fallback:** Pre-generated, slot-filled dialogue lines bundled in the Case JSONs ensure the game remains 100% playable even if the Hugging Face endpoint is sleeping or offline.
4. Every claim a suspect makes is written to their `claim_record` so client-side NLI contradiction checks work in both modes.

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
   - Client-side ModernBERT NLI validates the final written theory across `(culprit, crime_type, target, means, motive)` regardless of crime type.
5. **Unique-solution verification:**
   - Solve for a valid ground-truth world `W`.
   - Extract only the **observable clues** (physical evidence + honest witness observations + detectable lies).
   - Query the solver: *"Given only these observable clues, does any alternative `(culprit, crime_type, target, means, motive)` exist?"*
   - If ambiguous, add another clue/observation from `W` and re-check until the alternative query returns `UNSAT` (unique solution proven).
6. **Structured Case JSON:** export atomic `facts`, `claims`, `knows`, and `solution` into `web_client/public/cases/`. These atomic propositions feed directly into client-side NLI, gossip, and bluff checks.
7. **Story layering:** templates or the Hugging Face fine-tuned LLM render atmospheric dialogue and clue descriptions on top of the verified JSON—the prose layer never invents or alters facts.

---

## 9. Reinforcement Learning (RL) Plan

RL controls **high-level character tactics and balancing**, never raw case facts or NLI truth checks.

1. **Suspect Interrogation Policy (replaces static reaction matrix):**
   - *Goal:* suspects try to keep their secret hidden without contradicting their `claim_record`.
   - *State:* `stress`, `trust`, `player_tone`, topic sensitivity, evidence known to the suspect, prior claims, turn count.
   - *Actions (dialogue tactics):* `deny_firmly`, `deflect`, `partial_truth`, `blame_other_suspect`, `play_victim`, `stall`, `crack_and_confess`.
   - *Reward:* `+` hiding secrets and preserving trust; `−` contradicting prior claims (NLI-checked) or involuntarily slipping under high stress.
   - The chosen tactic is phrased by the Hugging Face LLM (or template fallback).
2. **Strategic Gossip & Cover-Up (between scenes):**
   - Culprit/accomplices run a lightweight policy to choose `warn(suspect, fact)`, `coordinate_alibi`, `frame(suspect)`, or `stay_quiet` based on what the player has already uncovered.
3. **Offline RL Detective (automated QA + optional Rival NPC):**
   - Wrap the headless case state in a Python Gymnasium environment and train an RL Detective (PPO) to question suspects, pick tones, bluff, and present contradictions.
   - *QA use:* filter generated cases in `casegen/` by turns-to-solve so cases are neither trivial (< 3 turns) nor dead-ends.
   - *Gameplay use:* optionally ship the policy as a Rival Detective NPC racing the player.
4. **Client-side deployment:** train offline in Python (`ml/` + `casegen/`); export small MLP policies (`< 50 KB` ONNX) to run in the browser Web Worker via `onnxruntime-web`.

---

## 10. Roadmap

| Phase | Goal | Key deliverables |
|---|---|---|
| **0. Setup** | Scaffold | `web_client/` (Vite + Three.js + React + TS), `ml/`, `casegen/`, `hf_llm_service/`, archive `godot_client/` |
| **1. Walkable room** | Feel | Three.js ortho/tilted camera, WASD XZ movement + collision, archive room greybox |
| **2. Atmosphere** | Horror | Flashlight `SpotLight` + shadows, `FogExp2`, lamp flicker, `EffectComposer` post-FX, Web Audio |
| **3. Interaction** | Investigate | Raycast interactables, evidence pickups, React journal, IndexedDB/localStorage save/load |
| **4. NPCs + dialogue** | Interrogate | NPC grid pathfinding, React dialogue UI, free-text input, claim records, scripted case #1 |
| **5. Client-side ML** | Smart | `ml.worker.ts` (`onnxruntime-web` / `Transformers.js`), ModernBERT tone → stress/trust, NLI contradiction checks, RL tactic MLP |
| **6. Board + theory** | Deduce | React investigation board (drag/connect), present-evidence, written theory scored by NLI |
| **7. Gossip + bluff** | Strategy | Knowledge graph, gossip ticks, bluff detection + validation |
| **8. Case gen + RL** | Replay | Python multi-crime generator + Z3 solver, shared-universe state, RL policies & QA playtester |
| **9. HF LLM** | Polish | Fine-tuned LLM in `hf_llm_service/`, streaming dialogue client, template fallback |
| **10. Ship** | Release | Static web deploy (Vercel/Cloudflare Pages), WebGPU/WASM perf pass, model caching |

---

## 11. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| ModernBERT ONNX browser op compatibility | Export with eager attention (no FlashAttention/unpadding) and test `onnxruntime-web` WebGPU + WASM early; distill to a smaller encoder if needed |
| Frame drops during inference | Run all ONNX inference inside `ml.worker.ts` (Web Worker) only on player submit/drag events, never per-frame |
| Initial model download size | Quantize ModernBERT to `int8`/`q4`, cache in IndexedDB, and show a clean loading progress bar on first launch |
| Hugging Face cold starts / rate limits | Stream responses with graceful timeout and automatic fallback to pre-generated template dialogue |
